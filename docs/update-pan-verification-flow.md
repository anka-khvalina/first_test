# Обновление верификации PAN

Требование по [Update PAN Verification Flow](https://infinto.atlassian.net/wiki/spaces/CBRD/pages/4325507107/Update+PAN+Verification+Flow).

Экран ввода PAN не меняется. Если Surepass недоступен, клиент не останавливается: шаг PAN закрывается без данных карты, а номер, имя, дата рождения и пол берутся из DigiLocker. Вызов HyperVerge и сохранение файлов остаются как в [IN-8242](https://infinto.atlassian.net/wiki/spaces/ITA/pages/4132339714/IN-8242.+MS2+Digilocker+Fetch+Pan). Части имени `TSPanFirstName`, `TSPanMiddleName`, `TSPanLastName` уже пишутся из имени Aadhaar по [IN-9822](https://infinto.atlassian.net/wiki/spaces/ITA/pages/4324163884/IN-9822+Update+Data+Validation+Logic+on+the+PAN+Verification+Page), здесь их не переделываем.

Проверки Kong в это требование не входят. Здесь только проставляется `TSPanSource = Kong`, когда PAN на стороне DigiLocker не получен.

## Общая схема

```mermaid
flowchart TD
    pan["Ввод PAN"] --> surepass["Surepass"]
    surepass -->|"успех"| ok["Экран подтверждения<br/>PANsource = Surepass"]
    surepass -->|"HTTP 500 или нет<br/>pan_status, aadhaar_seeding_status, category"| tech["Gateway отдаёт 200<br/>с пустым или неполным телом<br/>save: surepassVerified = false"]
    surepass -->|"отрицательный результат"| rej["Отказ"]
    ok --> std["Стандартный флоу"]
    tech --> dl["DigiLocker"]
    dl -->|"номер PAN есть,<br/>файл не обязателен"| dlok["PANsource = DigiLocker<br/>TSID, дата рождения, Name, GenderId"]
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

Зелёным показан путь, где PAN уже подтверждён и клиент идёт стандартным флоу. Для DigiLocker успех — непустой номер. Файла и фотографии может не быть. Красным — отказ: при отрицательном ответе Surepass DigiLocker не вызывается, при пустом результате проверок Kong клиент тоже не проходит дальше. Оранжевым — обход технической ошибки Surepass и случай, когда карточка PAN из DigiLocker не пришла.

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
11. После consent мобильное приложение вызывает `POST /client/digilocker/consent`. Внутри, параллельно с `/eAadhaarDetails`, при `EnablePanVerification = true` уходит `POST /digilocker/docDetails` с `pan = yes`, `panFile = yes`, `panXMLFile = yes`.
12. Карточка PAN в ответе выглядит так. `file` и `xmlPanFile` приходят ссылками и могут отсутствовать. Имени отца в объекте нет: `swd` и `swd_indicator` не являются полями отца.

```json
{
  "doc_type": "pan",
  "pan": "",
  "name": "",
  "dob": "",
  "gender": "",
  "swd": "",
  "swd_indicator": "",
  "marital_status": "",
  "religion": "",
  "phone": "",
  "email": "",
  "issued_by_org": {},
  "issued_at": "",
  "issue_date": "",
  "verified_on": "",
  "valid_from_date": ""
}
```

13. Топик `client.pan-verify-log` уже есть. В его контракте есть номер, дата рождения и пол. Поля `name` нет.
14. По `IN-9822` после подтверждения DigiLocker имя Aadhaar уже раскладывается в `TSPanFirstName`, `TSPanMiddleName`, `TSPanLastName` и в `Name`. Номер, дата рождения и пол из карточки PAN в `Contact` не пишутся.

## Что делаем

### Новый флоу

```plantuml
@startuml
title Верификация PAN: техническая ошибка Surepass и карточка DigiLocker

actor "Клиент" as client
participant "Мобильное\nприложение" as app
participant "GatewayService" as gw
participant "ClientService" as cs
participant "Surepass" as sp
participant "HyperVerge" as hv
participant "ApplicationService" as aps
collections "S3" as s3
database "CRM Contact" as crm
queue "panverification.done" as done
queue "client.pan-verify-log" as kafka

== Шаг PAN ==

client -> app: вводит номер PAN
app -> gw: GET /pan/Surepass/{pan}/details
gw -> cs: GET /api/v1/pan/Surepass/{pan}/details
cs -> sp: запрос PAN
sp --> cs: HTTP 500\nили нет pan_status,\naadhaar_seeding_status, category
cs -> cs: запись в PanSurpassLog\nоткат счётчика попыток
cs --> gw: HTTP 500
gw --> app: HTTP 200\nпустое тело или часть полей

note over app
  экран подтверждения не показываем
end note

app -> gw: POST /pan/Surepass/save\npan, surepassVerified = false
gw -> cs: POST /api/v1/pan/Surepass/save
cs -> cs: iti_pan_parsed не ищем и не создаём
note over crm: Contact не обновляем

alt новый клиент
  cs -> aps: CompleteStep, шаг PanStarted
  cs -> done: contactId, surepassVerified = false\nбез номера PAN
  done -> aps: сообщение
  aps -> aps: закрыть PanVerification\nAadhaar verification, InProgress\nCompleteStep, шаг PanDone
  note over aps: application.Pan не меняем
else клиент не новый
  note over cs: PanStarted и топик не вызываем
end

== DigiLocker ==

client -> app: подтверждает DigiLocker
app -> gw: POST /client/digilocker/consent
gw -> cs: POST /client/digilocker/consent

alt EnablePanVerification выключен\nили по заявке есть iti_pan_integration
  note over cs: docDetails не вызываем\nданные Surepass не перезаписываем
else функциональность включена\nи записи по заявке нет
  cs -> hv: POST /digilocker/docDetails\npan, panFile, panXMLFile = yes
  hv --> cs: карточка PAN
  alt номер PAN есть
    alt pdf и xml
      cs -> s3: оба файла
      cs -> cs: ALL_FOUND
    else один файл
      cs -> s3: тот файл, который пришёл
      cs -> cs: PAN_FOUND
    else файлов нет
      cs -> cs: PARTIAL_FAILURE
    end
    cs -> kafka: Pan, Name, Dob, Gender, PanStatus
    kafka -> cs: сообщение
    cs -> crm: TSID, TSBirthDate, Name, GenderId\nTSPanSource = DigiLocker
    note over crm
      имя отца не пишем
      TSPanFirst/Middle/Last не трогаем
    end note
    kafka -> aps: сообщение
    aps -> aps: application.Pan = номер карточки
  else нет номера, ошибка или нет consent
    cs -> kafka: PanStatus без карточки
    kafka -> cs: сообщение
    cs -> crm: TSPanSource = Kong
    note over crm: TSID, дата рождения,\nName и GenderId не меняем
  end
end

app --> client: шаг продолжается
@enduml
```

Как читается схема.

1. Клиент вводит номер на том же экране. Приложение запрашивает `details`. Surepass отвечает HTTP 500 либо в ответе нет `pan_status`, `aadhaar_seeding_status` или `category`.
2. Сырой ответ пишется в `PanSurpassLog`. Счётчик попыток откатывается. ClientService отвечает Gateway HTTP 500. Мобильное приложение этот 500 не видит: Gateway отдаёт ему HTTP 200 с пустым телом или с теми полями, которые удалось разобрать.
3. Экран подтверждения не открывается. Приложение сразу вызывает `save` с введённым номером и `surepassVerified: false`.
4. `save` не ищет `iti_pan_parsed` и не обновляет `Contact`. Номер, дата рождения, имя, пол и `TSPanSource` запишутся позже из `client.pan-verify-log`.
5. Новый клиент получает `PanStarted` и сообщение `panverification.done` без номера. Шаг `PanVerification` закрывается, заявка переходит в Aadhaar verification, фиксируется `PanDone`. `application.Pan` пока пустой.
6. На подтверждении DigiLocker карточка PAN запрашивается, если функциональность включена и по этой заявке нет записи `iti_pan_integration`. После успешного Surepass запись есть, `docDetails` не вызывается.
7. Непустой номер — успешная верификация. Оба файла дают `ALL_FOUND`, один файл даёт `PAN_FOUND`, отсутствие файлов даёт `PARTIAL_FAILURE`. Пришедшие файлы сохраняются в S3.
8. В `client.pan-verify-log` уходят номер, имя, дата рождения, пол и `PanStatus`. Из сообщения в контакт пишутся `TSID`, `TSBirthDate`, `Name`, `GenderId` и `TSPanSource = DigiLocker`. Имя отца не пишется. Части имени из `IN-9822` не перезаписываются.
9. `application.Pan` получает номер карточки, в том числе когда он отличается от номера, введённого на шаге PAN.
10. Если номера нет, провайдер ответил ошибкой или consent на PAN не было, в контакт пишется только `TSPanSource = Kong`. Пустые поля карточки ничего не затирают.

Ответы `details` 400 и 404 на схеме нет: они остаются как сейчас. Успешный 200 с полной карточкой тоже остаётся прежним и на схему обхода не попал.

### 1. Экран

Поля и ввод номера PAN остаются. Если Gateway вернул HTTP 200 с пустым телом или без полного набора полей карточки, экран подтверждения не показываем: мобильное приложение сразу вызывает `save` и открывает шаг DigiLocker.

Полный набор для экрана подтверждения: номер, статус, имя и пол. Пустого поля среди них быть не должно.

### 2. [ClientService] `GET /api/v1/pan/Surepass/{pan}/details`

Метод отвечает **HTTP 500**, если выполняется любое из условий:

1. Surepass в рамках этого GET ответил HTTP 500.
2. В ответе Surepass не пришло `pan_status`, `aadhaar_seeding_status` или `category`. Достаточно отсутствия одного поля.

Сырой ответ вендора наружу не кладём. Его, как и сейчас, пишем в лог `PanSurpassLog`.

В обоих случаях запись в `iti_pan_integration` по этой заявке не создаётся. Отдельный признак `surepass_verified` не нужен: на DigiLocker решение принимается по наличию этой записи. Счётчик неуспешных попыток не увеличивается, клиент не попадает в чёрный список. Сейчас попытка списывается до вызова вендора, для этих двух случаев строку создавать не нужно.

Остальные ответы метода не меняются: 200 с полной карточкой, 400 на `pan_status = N` и title `M/s`, 404 на пустой или неразобранный ответ. Пришедшее поле с неверным значением — не этот случай: его по-прежнему отклоняем как сейчас.

#### [GatewayService] `GET /gatewayservice/clients/api/v1/pan/Surepass/{pan}/details`

500 от ClientService на этот GET мобильному приложению не отдаём. Gateway отвечает **HTTP 200**.

1. Surepass ответил HTTP 500, разобрать нечего. Тело ответа пустое.
2. Ответ разобран, но нет `pan_status`, `aadhaar_seeding_status` или `category`. В тело попадают только те поля карточки, которые пришли: `panNumber`, `panStatus`, `firstName`, `middleName`, `lastName`, `gender`, `nameOnCard`. Непришедшие поля не подставляем.

Это не успешный `GetPanDetailsResponseDto`. 400 и 404 Gateway проксирует как сейчас.

### 3. [GatewayService] `POST /gatewayservice/clients/api/v1/pan/Surepass/save`

На HTTP 200 с пустым телом или без полного набора полей приложение не показывает экран подтверждения и сразу вызывает `POST /gatewayservice/clients/api/v1/pan/Surepass/save` с номером из поля и признаком, что проверку Surepass надо пропустить:

```json
{
  "pan": "TESTQ1234Q",
  "surepassVerified": false
}
```

`fatherFirstName`, `fatherLastName`, `fatherMiddleName` и `dob` в этом вызове необязательны. Для обычного сохранения, без этого признака, они остаются обязательными, как сейчас.

### 4. [ClientService] `POST /api/v1/pan/Surepass/save`

Контракт тела:

| Параметр | Обязательность | Тип | Описание |
| --- | --- | --- | --- |
| `pan` | да | string | Номер PAN, который клиент ввёл на экране |
| `surepassVerified` | нет | bool | Новый параметр, сейчас в контракте его нет. `false` — проверка Surepass не пройдена, карточку не ищем. Не передан или `true` — обычное сохранение |
| `fatherFirstName` | да, если `surepassVerified` не передан или `true` | string | Имя отца. При `surepassVerified: false` можно не передавать |
| `fatherLastName` | да, если `surepassVerified` не передан или `true` | string | Фамилия отца. При `surepassVerified: false` можно не передавать |
| `fatherMiddleName` | нет | string | Отчество отца. И сейчас необязательное |
| `dob` | да, если `surepassVerified` не передан или `true` | string | Дата рождения. При `surepassVerified: false` можно не передавать |

```json
{
  "pan": "TESTQ1234Q",
  "surepassVerified": false
}
```

Метод принимает вызов в любом случае.

Обычный `save`, когда `surepassVerified` не передан или равен `true`:

1. Сохранение идёт как сейчас.
2. Запись `iti_pan_integration` по этой заявке уже есть: её создал успешный `details`. На consent из-за этой записи `docDetails` не вызывается, данные Surepass не перезаписываются. Условие вызова — в пункте 6.

При `surepassVerified: false` метод делает следующее.

1. `iti_pan_parsed` не ищет и не создаёт. Сейчас без этой строки `save` отвечает 400 «No confirmed pan found for current client» и шаг не закрывает. На этой ветке такой проверки нет.
2. `Contact` не обновляет.
3. Номер, дату рождения, `Name`, `GenderId` и `TSPanSource` позже пишет потребитель `client.pan-verify-log`. Это пункт 10.
4. `TSPanFirstName`, `TSPanMiddleName` и `TSPanLastName` пишет [IN-9822](https://infinto.atlassian.net/wiki/spaces/ITA/pages/4324163884/IN-9822+Update+Data+Validation+Logic+on+the+PAN+Verification+Page) из имени Aadhaar.
5. Имя отца не заполняет.
6. Для нового клиента закрывает только шаг:
    1. `POST /api/v1/Registration/CompleteStep/{contactId}` со шагом `PanStarted`.
    2. Сообщение в `in.*.client.panverification.done` без номера PAN:

    ```json
    {
      "contactId": "...",
      "surepassVerified": false
    }
    ```

7. Номер из тела `save` в топик и в `application.Pan` не кладёт. `ClientRegistrationConsumer` закрывает `PanVerification`, переводит заявку в Aadhaar verification и вызывает `CompleteStep` со шагом `PanDone`. Номер заявки запишется из карточки DigiLocker.
8. Для клиента, который не новый, `PanStarted` и топик не вызывает. Так устроен текущий успешный `save`.

### 5. `Contact.TSPanSource`

В CRM `Contact` добавляем поле `TSPanSource`. Значения: `Surepass`, `DigiLocker`, `Kong`.

- Обычный успешный `save`, без признака пропуска: `TSPanSource = Surepass`.
- `save` с `surepassVerified: false`: поле не заполняем. Записи `iti_pan_integration` по заявке нет, её не создаём и на `save`.
- Карточка DigiLocker с непустым номером: `TSPanSource = DigiLocker`.
- Данных PAN нет, техническая ошибка или нет consent: `TSPanSource = Kong`.

### 6. Когда запрашиваем карточку

`POST /client/digilocker/consent` ищет запись `iti_pan_integration` по текущей заявке и решает, вызывать ли `POST /digilocker/docDetails`. Признак `surepass_verified` не храним.

1. `EnablePanVerification` выключен. `docDetails` не вызывается.
2. `EnablePanVerification` включён и запись по заявке есть. Её создаёт `details`, когда Surepass не ответил 500 и прислал `pan_status`, `aadhaar_seeding_status` и `category`. `docDetails` не вызывается. Номер, имя и остальные данные Surepass не перезаписываются.
3. `EnablePanVerification` включён и записи по заявке нет. Так бывает после HTTP 500 от Surepass или когда одно из трёх полей не пришло. `docDetails` вызывается.

Смотрим запись успешного `details` по этой заявке. Строка счётчика неуспешной попытки, если она есть после 400 или 404, успехом Surepass не считается: с таким ответом клиент до DigiLocker не доходит.

Aadhaar на этом шаге обрабатывается как сейчас и от статуса PAN не зависит. Ошибка PAN не меняет ответ consent и не останавливает клиента.

### 7. [ClientService] разбор карточки PAN

Берём элемент `result.details[]`, у которого `doc_type = pan`. Данные PAN есть, если `pan` не пустой.

| Поле карточки | Куда |
| --- | --- |
| `pan` | `Contact.TSID` и `application.Pan` |
| `name` | `Contact.Name` |
| `dob` | `Contact.TSBirthDate` |
| `gender` | `Contact.GenderId` |
| `phone`, `email`, `issue_date`, `verified_on` | запись `pan_verification`, как в `IN-8242` |
| `swd`, `swd_indicator` | никуда в имя отца |

`TSPanFatherFirstName`, `TSPanFatherMiddleName` и `TSPanFatherLastName` из этого ответа не заполняются.

`name` кладём в `Contact.Name` одной строкой, как пришло. Повторно резать его на first, middle и last не нужно.

### 8. [ClientService] статусы файла

Все три статуса ниже означают, что PAN верифицирован. В топик `client.pan-file-upload` файл уходит только когда его скачали.

1. HTTP 200, данные PAN есть, пришли и `result.details[].file`, и `result.details[].xmlPanFile`. Оба файла скачиваются и кладутся в S3: pdf по пути `/contacts/{contactId}/documents/PanFile/{applicationId}.pdf`, xml по пути `/contacts/{contactId}/documents/xmlPanFile/{applicationId}.xml`, бакет `pan-digilocker-documents`. Статус `ALL_FOUND`.
2. HTTP 200, данные PAN есть, пришёл только один из этих файлов. Скачивается и сохраняется тот, который пришёл. Статус `PAN_FOUND`.
3. HTTP 200, данные PAN есть, обоих файлов нет. В S3 ничего не кладётся. Статус `PARTIAL_FAILURE`.

Если ссылка на файл есть, но скачать его не удалось, данные PAN всё равно считаются полученными. Статус файла `FAILED`, `TSPanSource` при непустом `pan` всё равно `DigiLocker`.

`ALL_FOUND` добавляется к списку `pan_status` рядом с уже описанными `PAN_FOUND`, `PARTIAL_FAILURE`, `NO_DOCUMENT_FOUND`, `FAILED` и `PROVIDER_ERROR`. В `pan_verification` дополнительно сохраняется `name`.

### 9. Топик `client.pan-verify-log`

Топик уже есть. В `PanDetails` добавляется имя и наш статус:

| Поле | Когда заполнено |
| --- | --- |
| `PanDetails.Pan` | номер из карточки |
| `PanDetails.Name` | `name` из карточки |
| `PanDetails.Dob` | `dob` |
| `PanDetails.Gender` | `gender` |
| `PanStatus` | `ALL_FOUND`, `PAN_FOUND`, `PARTIAL_FAILURE`, `FAILED`, `NO_DOCUMENT_FOUND` или `PROVIDER_ERROR` |

Остальные поля контракта не меняются. Номер, имя, дата рождения, телефон и почта в логе маскируются, как уже требуется в `IN-8242`.

```json
{
  "contactId": "...",
  "applicationId": "...",
  "panStatus": "PARTIAL_FAILURE",
  "panDetails": {
    "pan": "TESTQ1234Q",
    "name": "Amit Kumar Sharma",
    "dob": "1990-01-31",
    "gender": "M"
  }
}
```

### 10. [ClientService] запись в Contact из топика

`Contact` обновляет потребитель `client.pan-verify-log`.

При `PanStatus` равном `ALL_FOUND`, `PAN_FOUND`, `PARTIAL_FAILURE` или `FAILED`, если `PanDetails.Pan` не пустой:

- `TSID` = `PanDetails.Pan`
- `TSBirthDate` = `PanDetails.Dob`, если дата не пустая
- `Name` = `PanDetails.Name`, если строка не пустая
- `GenderId` = `CreatioConsts.Gender.Male` для `M` и `Male`, `CreatioConsts.Gender.Female` для `F` и `Female`
- `TSPanSource` = `DigiLocker`

Пустые `name`, `dob` и нераспознанный `gender` уже записанные значения не затирают. Имя из `IN-9822` остаётся, если в карточке PAN имени нет.

`TSPanFirstName`, `TSPanMiddleName` и `TSPanLastName` этот потребитель не меняет.

Номер, который клиент ввёл на шаге PAN, после обхода Surepass не лежит ни в `Contact.TSID`, ни в `application.Pan`. Для сравнения берётся номер из последнего `GET /api/v1/pan/Surepass/{pan}/details` этого контакта.

Если номер карточки другой, в `TSID` и в `application.Pan` остаётся номер DigiLocker. Вместе с ним записываются дата рождения, `Name` и `GenderId` из этой карточки. Если номера совпадают, запись та же: оба поля получают этот номер, потому что до DigiLocker они пустые.

`application.Pan` обновляет `ApplicationService` по тому же сообщению, когда верификация успешна и `PanDetails.Pan` не пустой.

### 11. Неуспех, `PANsource = Kong`

`TSPanSource = Kong`, и личные поля не меняются, если выполняется любое из условий:

- HTTP 200 и `code = NO_DOC_FOUND`
- в ответе нет элемента с `doc_type = pan` или `pan` пустой
- `docDetails` вернул 4xx, 5xx, timeout или другую техническую ошибку, статус `PROVIDER_ERROR`
- клиент не дал consent на получение PAN

`TSID`, `TSBirthDate`, `Name`, `GenderId` и `application.Pan` в этих случаях не перезаписываются. Имя Aadhaar, уже сохранённое по `IN-9822`, остаётся именем клиента. Проверку PAN дальше делает Kong.

## Приёмка

1. Экран ввода PAN тот же. На HTTP 200 с пустым телом или без номера, статуса, имени и пола экран подтверждения не открывается, следующим открывается DigiLocker.
2. Surepass ответил HTTP 500. ClientService отвечает Gateway 500. Мобильное приложение получает HTTP 200 с пустым телом. Запись `iti_pan_integration` по заявке не создаётся, клиент не попадает в чёрный список.
3. В ответе Surepass нет `pan_status`, `aadhaar_seeding_status` или `category`. ClientService отвечает 500. Gateway отвечает 200 и отдаёт только пришедшие поля карточки. Запись `iti_pan_integration` по заявке не создаётся.
4. Surepass ответил 200 с валидным PAN и всеми тремя полями. Ответ `details`, экран подтверждения и `save` работают как сейчас. По заявке есть запись `iti_pan_integration`. После `save` у контакта `TSPanSource = Surepass`. На consent вызов `docDetails` не уходит, даже если `EnablePanVerification` включён.
5. Мобильное приложение после пустого или неполного 200 вызывает `POST /gatewayservice/clients/api/v1/pan/Surepass/save` с введённым PAN и `surepassVerified: false`, без имени отца и даты рождения. Метод отвечает успехом.
6. На этом `save` `Contact` не меняется, строка `iti_pan_parsed` не создаётся. Записи `iti_pan_integration` по заявке нет.
7. Для нового клиента уходят `PanStarted` и сообщение `panverification.done` без номера, с `surepassVerified: false`. Шаг `PanVerification` закрывается, заявка переходит в Aadhaar verification, фиксируется `PanDone`. `application.Pan` до DigiLocker остаётся прежним.
8. Surepass не подтвердил PAN, записи `iti_pan_integration` по заявке нет, `EnablePanVerification` включён. Consent запрашивает карточку. Оба файла скачиваются в свои пути S3, статус `ALL_FOUND`, `TSPanSource = DigiLocker`. При выключенном `EnablePanVerification` вызова `docDetails` нет.
9. Пришёл только pdf или только xml. Сохраняется один файл, статус `PAN_FOUND`, `TSPanSource = DigiLocker`.
10. Номер PAN есть, файлов нет. S3 пустой, статус `PARTIAL_FAILURE`, `TSPanSource = DigiLocker`. Клиент не видит ошибку и идёт дальше.
11. Ссылку на файл скачать не удалось, номер PAN в карточке есть. Статус `FAILED`, `TSPanSource = DigiLocker`, `TSID` записан.
12. Из сообщения топика в контакт попали `TSID`, непустые `TSBirthDate` и `Name`, `GenderId` по `M`/`F`. Имя отца осталось пустым. `TSPanFirstName`, `TSPanMiddleName` и `TSPanLastName` остались теми, что записал `IN-9822`.
13. В `client.pan-verify-log` есть `PanDetails.Name`. Пустое имя в сообщении не очищает `Contact.Name`.
14. Номер карточки отличается от номера последнего `details`. `TSID` и `application.Pan` равны номеру карточки.
15. `NO_DOC_FOUND`, пустой `pan`, техническая ошибка и отсутствие consent дают `TSPanSource = Kong`. `TSID`, дата рождения, `Name`, `GenderId` и `application.Pan` не меняются.
16. Ошибка PAN не меняет HTTP-ответ consent по Aadhaar и не останавливает шаг.
