# Техническая ошибка Surepass на шаге PAN

Первая итерация [Update PAN Verification Flow](https://infinto.atlassian.net/wiki/spaces/CBRD/pages/4325507107/Update+PAN+Verification+Flow).

Экран ввода PAN не меняется. Меняется только то, как клиент проходит шаг, если Surepass недоступен. Получение PAN через DigiLocker в эту итерацию не входит: его делаем отдельно, по уже описанному [IN-8242](https://infinto.atlassian.net/wiki/spaces/ITA/pages/4132339714/IN-8242.+MS2+Digilocker+Fetch+Pan).

## Общая схема

```mermaid
flowchart TD
    pan["Ввод PAN"] --> surepass["Surepass"]
    surepass -->|"успех"| ok["Экран подтверждения<br/>PANsource = Surepass"]
    surepass -->|"HTTP 5xx"| tech["Без экрана подтверждения<br/>save: PAN и surepassVerified = false<br/>Contact и PANsource не заполняем"]
    surepass -->|"отрицательный результат"| rej["Отказ"]
    ok --> std["Стандартный флоу"]
    tech --> dl["DigiLocker"]
    dl -->|"PAN получен"| dlok["PANsource = DigiLocker"]
    dl -->|"нет PAN, ошибка или нет consent"| kong["PANsource = Kong"]
    dlok --> std
    kong --> kcheck["Проверки Kong до бюро"]
    kcheck -->|"хотя бы одна успешна"| go["Продолжаем флоу"]
    kcheck -->|"все неуспешны"| krej["Отказ"]

    classDef start fill:#607d8b,color:#fff,stroke:#455a64
    classDef ok fill:#2e7d32,color:#fff,stroke:#1b5e20
    classDef tech fill:#ef6c00,color:#fff,stroke:#e65100
    classDef bad fill:#c62828,color:#fff,stroke:#b71c1c

    class pan,surepass start
    class ok,dlok,std,go ok
    class tech,dl,kong,kcheck tech
    class rej,krej bad
```

Зелёным показан путь, где PAN уже подтверждён и клиент идёт стандартным флоу. Красным — отказ: при отрицательном ответе Surepass DigiLocker не вызывается, при пустом результате проверок Kong клиент тоже не проходит дальше. Оранжевым — обход технической ошибки.

Этот документ описывает оранжевую ветку от ответа Surepass HTTP 5xx до входа на шаг DigiLocker. Разбор ответа DigiLocker и проверки Kong остаются следующими итерациями.

## Как сейчас

1. Клиент вводит номер PAN на текущем экране. Состав экрана не меняется.
2. Мобильное приложение вызывает `GET /gatewayservice/clients/api/v1/pan/Surepass/{pan}/details`. Он проксирует в `GET /api/v1/pan/Surepass/{pan}/details` (`SurepassController`).
3. Если Surepass ответил HTTP 5xx, наружу этот статус не отдаётся. `SurepassService.GetPanDetails` считает любой неуспешный HTTP неуспехом, а `SurepassController` отвечает **404** `PanDetailsAreNotFound`, «There is no valid Pan response». Полей деталей PAN в этом ответе нет. Попытка к этому моменту уже списана.
4. Если ответ Surepass разобран успешно, метод отвечает 200 и `GetPanDetailsResponseDto`: номер, статус, имя, пол, `nameOnCard`.
5. На ответе 200 мобильное приложение показывает экран подтверждения: Name, Gender, PAN ID и кнопка OK.
6. После подтверждения мобильное приложение вызывает `POST /api/v1/pan/Surepass/save` (`SurepassController`). Снаружи путь `POST /gatewayservice/clients/api/v1/pan/Surepass/save`. Обязательны `pan`, `fatherFirstName`, `fatherLastName` и `dob`. Без подтверждённой строки `iti_pan_parsed` метод отвечает 400.
7. `save` пишет в CRM `Contact` номер и имя из `iti_pan_parsed`, имя отца и дату рождения из тела запроса.
8. Для нового клиента `save` вызывает `POST /api/v1/Registration/CompleteStep/{contactId}` со шагом `PanStarted` и публикует `in.*.client.panverification.done` с `contactId` и `pan`.
9. `ClientRegistrationConsumer` по сообщению делает четыре действия:
    1. закрывает шаг `PanVerification`;
    2. пишет `message.Pan` в `application.Pan`;
    3. переводит заявку в Aadhaar verification, состояние `InProgress`;
    4. вызывает `POST /api/v1/Registration/CompleteStep/{contactId}` со шагом `PanDone`.
    Пункт 2 возможен только потому, что в сообщении есть номер. Пустое сообщение обновить заявку не может: писать нечего.
10. Поля `TSPanSource` в `Contact` нет.

## Что делаем

### Новый флоу

```plantuml
@startuml
title Техническая ошибка Surepass: новый флоу

actor "Клиент" as client
participant "Мобильное\nприложение" as app
participant "GatewayService" as gw
participant "ClientService" as cs
participant "Surepass" as sp
participant "ApplicationService" as aps
database "CRM Contact" as crm
queue "in.*.client.panverification.done" as kafka

client -> app: вводит номер PAN
app -> gw: GET /pan/Surepass/{pan}/details
gw -> cs: GET /api/v1/pan/Surepass/{pan}/details
cs -> sp: запрос PAN
sp --> cs: HTTP 5xx
cs -> cs: запись в PanSurpassLog\nоткат счётчика попыток
cs --> gw: HTTP 500\nerrorCode = TechnicalError\nбез полей PAN
gw --> app: HTTP 500 TechnicalError

note over app
  экран подтверждения не показываем
end note

app -> gw: POST /pan/Surepass/save\npan, surepassVerified = false
gw -> cs: POST /api/v1/pan/Surepass/save

cs -> cs: iti_pan_parsed не ищем и не создаём
note over crm
  не пишем TSID, части имени,
  имя отца, TSBirthDate, Name,
  GenderId и TSPanSource
end note

alt новый клиент
  cs -> aps: POST /Registration/CompleteStep/{contactId}\nшаг PanStarted
  cs -> kafka: contactId, surepassVerified = false\nбез номера PAN
  kafka -> aps: сообщение
  aps -> aps: закрыть шаг PanVerification
  note over aps: application.Pan не меняем
  aps -> aps: заявка в Aadhaar verification,\nсостояние InProgress
  aps -> aps: POST /Registration/CompleteStep/{contactId}\nшаг PanDone
else клиент не новый
  note over cs: PanStarted и топик не вызываем
end

app --> client: открываем шаг DigiLocker
@enduml
```

Как читается схема, сверху вниз.

1. Клиент вводит номер на том же экране. Приложение запрашивает `details`, шлюз передаёт вызов дальше, Surepass отвечает HTTP 5xx.
2. Сырой ответ пишется в `PanSurpassLog`. Счётчик неуспешных попыток для этого 5xx откатывается, в чёрный список клиент не попадает. Наружу уходит HTTP 500 с `errorCode = TechnicalError` и без полей деталей PAN.
3. Экран подтверждения с Name, Gender и PAN ID не открывается.
4. Приложение сразу вызывает `save` с номером из поля и `surepassVerified: false`. Имя отца и дата рождения в этом вызове не обязательны.
5. `save` принимает такое тело в любом случае. Строку `iti_pan_parsed` не ищет и не создаёт. В `Contact` не пишет `TSID`, части имени, имя отца, дату рождения, `Name`, `GenderId` и `TSPanSource`.
6. Для нового клиента дальше только смена шага: `PanStarted`, затем сообщение в `in.*.client.panverification.done` с контактом и `surepassVerified: false`. Номера PAN в сообщении нет, поэтому `application.Pan` обновить нельзя и консьюмер его не меняет.
7. Консьюмер закрывает `PanVerification`, переводит заявку в Aadhaar verification со состоянием `InProgress` и фиксирует `PanDone`.
8. Для клиента, который не новый, `PanStarted` и топик не вызываются. Так устроен и текущий успешный `save`.
9. Приложение открывает шаг DigiLocker. Что на нём происходит с PAN, схема не показывает: это следующая итерация.

Ответы 200, 400 и 404 у `details` на схеме нет: они остаются как сейчас и описаны в пунктах ниже.

### 1. Экран

Поля и ввод номера PAN остаются. Экран подтверждения после ответа Surepass на этом сценарии не показываем: мобильное приложение сразу открывает шаг DigiLocker.

### 2. [ClientService] `GET /api/v1/pan/Surepass/{pan}/details`

Если Surepass ответил HTTP 5xx, метод отвечает **HTTP 500**.

Тело — обычная ошибка сервиса, без полей деталей PAN (`panNumber`, `panStatus`, `firstName`, `middleName`, `lastName`, `gender`, `nameOnCard`):

```json
{
  "errorCode": "TechnicalError",
  "errorMessage": "Surepass technical error"
}
```

Сырой ответ вендора наружу не кладём. Его, как и сейчас, пишем в лог `PanSurpassLog`.

Такой 500 не увеличивает счётчик неуспешных попыток PAN и не приводит к чёрному списку. Сейчас попытка списывается до вызова вендора, для 5xx это списание нужно откатить.

Остальные ответы метода не меняются: 200 с деталями, 400 на `pan_status = N` и title `M/s`, 404 на пустой или неразобранный ответ.

### 3. [GatewayService] `POST /gatewayservice/clients/api/v1/pan/Surepass/save`

На HTTP 500 с `errorCode = TechnicalError` от `GET /api/v1/pan/Surepass/{pan}/details` приложение не показывает экран подтверждения и сразу вызывает `POST /gatewayservice/clients/api/v1/pan/Surepass/save`

с номером, который человек ввёл в поле, и признаком, что проверку Surepass надо пропустить:

```json
{
  "pan": "TESTQ1234Q",
  "surepassVerified": false
}
```

`fatherFirstName`, `fatherLastName`, `fatherMiddleName` и `dob` в этом вызове необязательны. Для обычного сохранения, без этого признака, они остаются обязательными, как сейчас.

### 4. [ClientService] `POST /api/v1/pan/Surepass/save` с `surepassVerified: false`

Метод принимает вызов в любом случае. Обработка идёт по параметрам тела: номер PAN и `"surepassVerified": false`.

Если `surepassVerified: false`, не ищем `iti_pan_parsed` и не создаём его. В `Contact` ничего из списка ниже не пишем. Эти данные появятся на следующем шаге:

- `TSID`
- `TSPanFirstName`, `TSPanMiddleName`, `TSPanLastName`
- `TSPanFatherFirstName`, `TSPanFatherMiddleName`, `TSPanFatherLastName`
- `TSBirthDate`
- `Name`
- `GenderId`

Сейчас `save` до смены шага не доходит, если нет подтверждённого `iti_pan_parsed`: сразу 400 «No confirmed pan found for current client». На ветке `surepassVerified: false` этой проверки нет, шаг закрывается без строки `iti_pan_parsed`.

Для нового клиента метод на этой ветке делает только смену шага:

1. `POST /api/v1/Registration/CompleteStep/{contactId}` со шагом `PanStarted`.
2. Пустое сообщение в `in.*.client.panverification.done`: контакт и признак, без номера и без данных карты.

```json
{
  "contactId": "...",
  "surepassVerified": false
}
```

Номер из тела `save` в топик не кладётся и в заявку не пишется. Заявку им обновить нельзя.

`ClientRegistrationConsumer` на `surepassVerified: false` выполняет пункты 1, 3 и 4 из текущего разбора топика: закрывает `PanVerification`, переводит заявку в Aadhaar verification и вызывает `POST /api/v1/Registration/CompleteStep/{contactId}` со шагом `PanDone`. Пункт 2 не выполняет, `application.Pan` не меняет. Клиент уходит на DigiLocker.

Для клиента, который не новый, `PanStarted` и топик не вызываются. Так устроен текущий успешный `save`.

### 5. `Contact.PANsource`

В CRM `Contact` добавляем поле `TSPanSource`. Значения те же, что в BRD: `Surepass`, `DigiLocker`, `Kong`. Поле пустое, пока источник не определён.

Куда писать:

- Обычный успешный `save`, без признака пропуска: `TSPanSource = Surepass`. Это то же место, где `save` уже обновляет контакт, отдельный вызов не нужен.
- `save` с `surepassVerified: false`: поле не заполняем. На этом шаге известно только то, что Surepass не ответил. DigiLocker ещё впереди, и ставить `Kong` рано: по BRD `Kong` означает, что PAN не подтверждён и на стороне DigiLocker.
- Вторая итерация, обработка `POST /client/digilocker/consent`, внутри которого вызывается HyperVerge `POST /digilocker/docDetails`. Постановка: [IN-8242](https://infinto.atlassian.net/wiki/spaces/ITA/pages/4132339714/IN-8242.+MS2+Digilocker+Fetch+Pan). Там уже есть статус `pan_verification`. Успешные PAN-данные дают `DigiLocker`. `NO_DOCUMENT_FOUND`, техническая ошибка и отсутствие consent дают `Kong`.

## Вне этой итерации

`POST /client/digilocker/consent` и вызов HyperVerge `POST /digilocker/docDetails`, разбор PAN-файла, сравнение номера PAN и запись имени из DigiLocker. Флаг `EnablePanVerification` пока не включаем.

## Приёмка

1. Экран ввода PAN тот же. После HTTP 500 экран подтверждения с Name, Gender и PAN ID не открывается, следующим открывается DigiLocker.
2. Surepass ответил HTTP 5xx. `GET /api/v1/pan/Surepass/{pan}/details` отвечает 500 и `TechnicalError`, без полей деталей PAN. Попытка PAN не списана, клиент не попадает в чёрный список.
3. Surepass ответил 200 с валидным PAN. Ответ `details`, экран подтверждения и `save` работают как сейчас. После `save` у контакта `TSPanSource = Surepass`.
4. Мобильное приложение после 500 вызывает `POST /gatewayservice/clients/api/v1/pan/Surepass/save` с введённым PAN и `surepassVerified: false`, без имени отца и даты рождения. Метод отвечает успехом.
5. На этом `save` поля `TSID`, части имени, имя отца, дата рождения, `Name`, `GenderId` и `TSPanSource` не меняются. Строка `iti_pan_parsed` не создаётся.
6. Для нового клиента уходят `PanStarted` и сообщение `panverification.done` без номера, с `surepassVerified: false`. Шаг `PanVerification` закрывается, заявка переходит в Aadhaar verification, фиксируется `PanDone`. `application.Pan` остаётся прежним.
