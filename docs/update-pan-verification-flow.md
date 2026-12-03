# Обновление верификации PAN

Требование по [Update PAN Verification Flow](https://infinto.atlassian.net/wiki/spaces/CBRD/pages/4325507107/Update+PAN+Verification+Flow).

Экран ввода PAN не меняется. Если Surepass не подтвердил PAN, шаг закрывается без данных карты, а номер, имя, дата рождения и пол берутся из DigiLocker. Вызов HyperVerge и сохранение файлов остаются как в [IN-8242](https://infinto.atlassian.net/wiki/spaces/ITA/pages/4132339714/IN-8242.+MS2+Digilocker+Fetch+Pan). `TSPanFirstName`, `TSPanMiddleName`, `TSPanLastName` уже пишутся из имени Aadhaar по [IN-9822](https://infinto.atlassian.net/wiki/spaces/ITA/pages/4324163884/IN-9822+Update+Data+Validation+Logic+on+the+PAN+Verification+Page).

Проверки Kong здесь не делаем. Проставляется только `Contact.TSPanSource = Kong`, когда PAN из DigiLocker не получен.

## Общая схема

```mermaid
flowchart TD
    pan["Ввод PAN"] --> surepass["Surepass"]
    surepass -->|"успех"| ok["Экран подтверждения<br/>Contact.TSPanSource = Surepass"]
    surepass -->|"HTTP 500 или пустые<br/>pan_status, aadhaar_seeding_status, category"| tech["GET details закрывает шаг<br/>confirmed = true<br/>nextStep, save не вызывается"]
    surepass -->|"отрицательный результат"| rej["Отказ"]
    ok --> std["Стандартный флоу"]
    tech --> dl["POST /digilocker/docDetails"]
    dl -->|"pan не пустой"| dlok["Contact.TSPanSource = DigiLocker<br/>Contact.TSID, Contact.TSBirthDate,<br/>Contact.Name, Contact.GenderId"]
    dl -->|"нет pan, ошибка или нет consent"| kong["Contact.TSPanSource = Kong"]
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

Зелёный путь — PAN подтверждён. Для DigiLocker достаточно непустого `pan`, файл не обязателен. Красный — отказ: отрицательный ответ Surepass не ведёт на DigiLocker, пустой результат проверок Kong тоже останавливает клиента. Оранжевый — Surepass не подтвердил PAN либо карточка DigiLocker не получена.

## Как сейчас

1. Клиент вводит номер PAN. Состав экрана не меняется.
2. Мобильное приложение вызывает `GET /gatewayservice/clients/api/v1/pan/Surepass/{pan}/details`. Он проксирует в `GET /api/v1/pan/Surepass/{pan}/details` (`SurepassController`).
3. Если Surepass ответил HTTP 5xx, `SurepassService.GetPanDetails` считает любой неуспешный HTTP неуспехом, а `SurepassController` отвечает **404** `PanDetailsAreNotFound`, «There is no valid Pan response». Полей деталей PAN нет. Попытка уже списана.
4. Успешный разбор отвечает 200 и `GetPanDetailsResponseDto`: номер, статус, имя, пол, `nameOnCard`.
5. На 200 мобильное приложение показывает экран подтверждения: Name, Gender, PAN ID и кнопка OK.
6. После подтверждения мобильное приложение вызывает `POST /gatewayservice/clients/api/v1/pan/Surepass/save`. Он проксирует в `POST /api/v1/pan/Surepass/save` (`SurepassController`). Обязательны `pan`, `fatherFirstName`, `fatherLastName` и `dob`. Без строки `iti_pan_parsed` метод отвечает 400 «No confirmed pan found for current client».
7. `POST /api/v1/pan/Surepass/save` пишет в `Contact` номер и имя из `iti_pan_parsed`, имя отца и дату рождения из тела запроса.
8. Для нового клиента `POST /api/v1/pan/Surepass/save` вызывает `POST /api/v1/Registration/CompleteStep/{contactId}` со шагом `PanStarted` и публикует `in.*.client.panverification.done` с `contactId` и `pan`.
9. `ClientRegistrationConsumer` по `in.*.client.panverification.done`:
    1. закрывает шаг `PanVerification`;
    2. пишет `message.Pan` в `application.Pan`;
    3. переводит заявку в Aadhaar verification, состояние `InProgress`;
    4. вызывает `POST /api/v1/Registration/CompleteStep/{contactId}` со шагом `PanDone`.
    Пункт 2 выполняется только когда в сообщении есть номер.
10. Поля `Contact.TSPanSource` нет.
11. Мобильное приложение вызывает `POST /client/digilocker/consent`. Внутри, параллельно с `/eAadhaarDetails`, при `EnablePanVerification = true` уходит `POST https://ind-verify.hyperverge.co/api/digilocker/docDetails` с `pan = yes`, `panFile = yes`, `panXMLFile = yes`.
12. Карточка PAN:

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

`file` и `xmlPanFile` приходят ссылками и могут отсутствовать. `swd` и `swd_indicator` не являются `Contact.TSPanFatherFirstName`, `Contact.TSPanFatherMiddleName`, `Contact.TSPanFatherLastName`.

13. Топик `client.pan-verify-log` уже есть. В контракте есть номер, дата рождения и пол. Поля `PanDetails.Name` нет.
14. По [IN-9822](https://infinto.atlassian.net/wiki/spaces/ITA/pages/4324163884/IN-9822+Update+Data+Validation+Logic+on+the+PAN+Verification+Page) имя Aadhaar раскладывается в `Contact.TSPanFirstName`, `Contact.TSPanMiddleName`, `Contact.TSPanLastName` и `Contact.Name`. Номер, дата рождения и пол из карточки PAN в `Contact` не пишутся.

## Что делаем

### Новый флоу

```plantuml
@startuml
title Верификация PAN: Surepass не подтвердил карточку, PAN берём из DigiLocker

actor "Клиент" as client
participant "Мобильное\nприложение" as app
participant "GatewayService" as gw
participant "ClientService" as cs
participant "Surepass" as sp
participant "HyperVerge" as hv
participant "ApplicationService" as aps
collections "S3" as s3
database "CRM Contact" as crm
queue "in.*.client.panverification.done" as done
queue "client.pan-verify-log" as kafka

== Шаг PAN ==

client -> app: вводит номер PAN
app -> gw: GET /gatewayservice/clients/api/v1/pan/Surepass/{pan}/details
gw -> cs: GET /api/v1/pan/Surepass/{pan}/details
cs -> sp: запрос PAN
sp --> cs: HTTP 500\nили пустые pan_status,\naadhaar_seeding_status, category
cs -> cs: PanSurpassLog\niti_pan_integration не создаём

alt новый клиент
  cs -> aps: POST /api/v1/Registration/CompleteStep/{contactId}\nшаг PanStarted
  cs -> done: contactId, без pan
  done -> aps: сообщение
  aps -> aps: закрыть PanVerification\nAadhaar verification, InProgress\nPOST /api/v1/Registration/CompleteStep/{contactId}\nшаг PanDone
  note over aps: application.Pan не меняем
else клиент не новый
  note over cs: PanStarted и топик не вызываем
end

cs --> gw: HTTP 500
gw --> app: HTTP 200\nconfirmed = true\nпустое тело или часть полей
app -> app: nextStep
note over app
  шаг уже закрыт
  экран подтверждения не показываем
  POST /api/v1/pan/Surepass/save не вызываем
end note

== DigiLocker ==

client -> app: подтверждает DigiLocker
app -> gw: POST /client/digilocker/consent
gw -> cs: POST /client/digilocker/consent

alt EnablePanVerification выключен\nили по заявке есть iti_pan_integration\nуспешного details
  note over cs: POST /digilocker/docDetails не вызываем
else EnablePanVerification включён\nи такой записи нет
  cs -> hv: POST https://ind-verify.hyperverge.co/api/digilocker/docDetails\npan, panFile, panXMLFile = yes
  hv --> cs: карточка PAN
  alt pan не пустой
    alt file и xmlPanFile
      cs -> s3: оба файла
      cs -> cs: ALL_FOUND
    else один файл
      cs -> s3: тот файл, который пришёл
      cs -> cs: PAN_FOUND
    else файлов нет
      cs -> cs: PARTIAL_FAILURE
    end
    cs -> kafka: PanDetails.Pan, PanDetails.Name,\nPanDetails.Dob, PanDetails.Gender, PanStatus
    kafka -> cs: сообщение
    cs -> crm: Contact.TSID, Contact.TSBirthDate,\nContact.Name, Contact.GenderId\nContact.TSPanSource = DigiLocker
    kafka -> aps: сообщение
    aps -> aps: application.Pan = PanDetails.Pan
  else нет pan, ошибка или нет consent
    cs -> kafka: PanStatus без карточки
    kafka -> cs: сообщение
    cs -> crm: Contact.TSPanSource = Kong
  end
end

app --> client: шаг продолжается
@enduml
```

Как читается схема.

1. Клиент вводит PAN. Мобильное приложение вызывает `GET /gatewayservice/clients/api/v1/pan/Surepass/{pan}/details`.
2. Surepass ответил HTTP 500 либо `pan_status`, `aadhaar_seeding_status` или `category` не пришли или пустые. `GET /api/v1/pan/Surepass/{pan}/details` не создаёт `iti_pan_integration`. Для нового клиента этот же вызов до ответа закрывает шаг: `POST /api/v1/Registration/CompleteStep/{contactId}` со шагом `PanStarted` и `in.*.client.panverification.done` с `contactId`, без `pan`. `ClientRegistrationConsumer` закрывает `PanVerification`, переводит заявку в Aadhaar verification и вызывает `POST /api/v1/Registration/CompleteStep/{contactId}` со шагом `PanDone`. `application.Pan` пустой.
3. Повторное нажатие кнопки повторяет тот же вызов. Шаг остаётся закрытым, `application.Pan` пустым, `Contact` не меняется.
4. Мобильное приложение получает HTTP 200 с `confirmed = true` и пустым или неполным телом. Экран подтверждения не открывается. `POST /gatewayservice/clients/api/v1/pan/Surepass/save` не вызывается. Мобильное приложение вызывает `nextStep`. `nextStep` шаг не двигает: к этому моменту он уже закрыт.
5. На `POST /client/digilocker/consent` карточка запрашивается, если `EnablePanVerification` включён и по заявке нет записи `iti_pan_integration` успешного `GET /api/v1/pan/Surepass/{pan}/details`.
6. Вызов `POST https://ind-verify.hyperverge.co/api/digilocker/docDetails`. Непустой `pan` — успех: `ALL_FOUND`, `PAN_FOUND` или `PARTIAL_FAILURE`. В `client.pan-verify-log` уходят `PanDetails.Pan`, `PanDetails.Name`, `PanDetails.Dob`, `PanDetails.Gender`, `PanStatus`.
7. Потребитель пишет `Contact.TSID`, `Contact.TSBirthDate`, `Contact.Name`, `Contact.GenderId`, `Contact.TSPanSource = DigiLocker`. `ApplicationService` пишет `application.Pan`.
8. Нет `pan`, ошибка или нет consent: в `Contact` пишется только `Contact.TSPanSource = Kong`.

`GET /api/v1/pan/Surepass/{pan}/details` со статусами 400 и 404 на схеме нет: они остаются как сейчас.

### 1. Экран

Поля и ввод номера PAN остаются. Экран подтверждения открывается на HTTP 200 от `GET /gatewayservice/clients/api/v1/pan/Surepass/{pan}/details` с непустыми `panNumber`, `panStatus`, именем и `gender`. После OK мобильное приложение вызывает `POST /gatewayservice/clients/api/v1/pan/Surepass/save`.

`confirmed = true`: экран подтверждения не показываем и `POST /gatewayservice/clients/api/v1/pan/Surepass/save` не вызываем. Мобильное приложение вызывает `nextStep`. Шаг к этому моменту уже закрыт в `GET /api/v1/pan/Surepass/{pan}/details`.

### 2. [ClientService] `GET /api/v1/pan/Surepass/{pan}/details`

Метод отвечает **HTTP 500**, если выполняется любое условие:

1. Surepass на этот GET ответил HTTP 500.
2. `pan_status`, `aadhaar_seeding_status` или `category` не пришли или пришли пустыми. Достаточно одного такого поля.

Сырой ответ пишется в `PanSurpassLog` и наружу не отдаётся.

В обоих случаях, до ответа:

1. Запись `iti_pan_integration` по этой заявке не создаётся. Поле `confirmed` в `iti_pan_integration`, `iti_pan_parsed` и `Contact` не пишется.
2. Счётчик неуспешных попыток не увеличивается, клиент не попадает в чёрный список. Сейчас попытка списывается до вызова вендора, для этих ответов строку создавать не нужно.
3. `Contact` не обновляется. `POST /api/v1/pan/Surepass/save` на этой ветке не участвует.
4. Для нового клиента шаг закрывается здесь:
    1. `POST /api/v1/Registration/CompleteStep/{contactId}`, шаг `PanStarted`.
    2. `in.*.client.panverification.done` без `pan`:

    ```json
    {
      "contactId": "..."
    }
    ```

    `ClientRegistrationConsumer` закрывает `PanVerification`, переводит заявку в Aadhaar verification, состояние `InProgress`, и вызывает `POST /api/v1/Registration/CompleteStep/{contactId}`, шаг `PanDone`. `application.Pan` остаётся пустым.
5. Для клиента, который не новый, `PanStarted` и `in.*.client.panverification.done` не вызываются. Так устроен текущий успешный `POST /api/v1/pan/Surepass/save`.
6. Повторный вызов с тем же результатом оставляет то же состояние: шаг закрыт, `application.Pan` пустой, `Contact` без изменений, записи `iti_pan_integration` нет.

Успешный ответ — не HTTP 500 и в нём есть `pan_status`, `aadhaar_seeding_status` и `category`. Тогда метод отвечает 200 и `GetPanDetailsResponseDto` и создаёт запись `iti_pan_integration` по заявке. Это та запись, которую потом читает `POST /client/digilocker/consent`.

Не меняются: 400 на `pan_status = N` и title `M/s`, 404 на пустой или неразобранный ответ. Поле пришло, но значение неверное — по-прежнему отказ, не этот обход. Строка попытки на 400 и 404, если она пишется сейчас, успешной записью не является.

#### [GatewayService] `GET /gatewayservice/clients/api/v1/pan/Surepass/{pan}/details`

HTTP 500 от `GET /api/v1/pan/Surepass/{pan}/details` мобильному приложению не отдаём. Ответ **HTTP 200** с полем `confirmed = true`. Это не успешный `GetPanDetailsResponseDto`: `panStatus` в этом теле не заполняем.

| Поле | Обязательность | Тип | Описание |
| --- | --- | --- | --- |
| `confirmed` | да на этой ветке | boolean | `true`: шаг уже закрыт в `GET /api/v1/pan/Surepass/{pan}/details`. Мобильное приложение вызывает `nextStep` и не вызывает `POST /gatewayservice/clients/api/v1/pan/Surepass/save` |

1. Surepass ответил HTTP 500. В теле только `confirmed`.

```json
{
  "confirmed": true
}
```

2. `pan_status`, `aadhaar_seeding_status` или `category` не пришли или пустые. В теле `confirmed` и только пришедшие `panNumber`, `firstName`, `middleName`, `lastName`, `gender`, `nameOnCard`.

400 и 404 проксируются как сейчас. Успешный 200 с `GetPanDetailsResponseDto` проксируется как сейчас, без `confirmed`.

### 3. [ClientService] `POST /api/v1/pan/Surepass/save`

На ветке `confirmed = true` метод не вызывается. Его контракт остаётся для успешного Surepass.

| Параметр | Обязательность | Тип | Описание |
| --- | --- | --- | --- |
| `pan` | да | string | Номер PAN с экрана |
| `fatherFirstName` | да | string | Имя отца |
| `fatherLastName` | да | string | Фамилия отца |
| `fatherMiddleName` | нет | string | Отчество отца |
| `dob` | да | string | Дата рождения |

`POST /gatewayservice/clients/api/v1/pan/Surepass/save` проксирует в `POST /api/v1/pan/Surepass/save`. Метод ищет `iti_pan_parsed`, пишет `Contact`, ставит `Contact.TSPanSource = Surepass`. Для нового клиента вызывает `POST /api/v1/Registration/CompleteStep/{contactId}` со шагом `PanStarted` и публикует `in.*.client.panverification.done` с `contactId` и `pan`.

`Contact.TSID`, `Contact.TSBirthDate`, `Contact.Name`, `Contact.GenderId` на ветке DigiLocker пишет потребитель `client.pan-verify-log`, пункт 9. `Contact.TSPanFirstName`, `Contact.TSPanMiddleName`, `Contact.TSPanLastName` пишет [IN-9822](https://infinto.atlassian.net/wiki/spaces/ITA/pages/4324163884/IN-9822+Update+Data+Validation+Logic+on+the+PAN+Verification+Page) из имени Aadhaar. `Contact.TSPanFatherFirstName`, `Contact.TSPanFatherMiddleName`, `Contact.TSPanFatherLastName` из карточки DigiLocker не заполняются.

### 4. `Contact.TSPanSource`

В `Contact` добавляется `TSPanSource`. Значения: `Surepass`, `DigiLocker`, `Kong`.

1. Успешный `POST /api/v1/pan/Surepass/save`: `Contact.TSPanSource = Surepass`.
2. Ветка `confirmed = true`: поле не заполняем. Его позже ставит потребитель `client.pan-verify-log`.
3. В `client.pan-verify-log` непустой `PanDetails.Pan`: `Contact.TSPanSource = DigiLocker`.
4. `NO_DOCUMENT_FOUND`, пустой `pan`, техническая ошибка `docDetails` или нет consent: `Contact.TSPanSource = Kong`.

### 5. [ClientService] `POST /client/digilocker/consent`

Вызов `POST https://ind-verify.hyperverge.co/api/digilocker/docDetails` решается по записи `iti_pan_integration` текущей заявки.

1. `EnablePanVerification` выключен. `POST https://ind-verify.hyperverge.co/api/digilocker/docDetails` не вызывается.
2. `EnablePanVerification` включён и есть запись успешного `GET /api/v1/pan/Surepass/{pan}/details`. `POST https://ind-verify.hyperverge.co/api/digilocker/docDetails` не вызывается. Данные Surepass не перезаписываются.
3. `EnablePanVerification` включён и такой записи нет. `POST https://ind-verify.hyperverge.co/api/digilocker/docDetails` вызывается с `pan = yes`, `panFile = yes`, `panXMLFile = yes`.

Строка попытки после 400 или 404 этой записью не является.

`/eAadhaarDetails` от статуса PAN не зависит. Ошибка PAN не меняет HTTP-ответ `POST /client/digilocker/consent` и не останавливает шаг.

### 6. [ClientService] разбор карточки PAN

Берём элемент `result.details[]` с `doc_type = pan`. Данные PAN есть, если `pan` не пустой.

| Поле карточки | Куда |
| --- | --- |
| `pan` | `Contact.TSID` и `application.Pan` |
| `name` | `Contact.Name` |
| `dob` | `Contact.TSBirthDate` |
| `gender` | `Contact.GenderId` |
| `phone`, `email`, `issue_date`, `verified_on` | запись `pan_verification`, как в [IN-8242](https://infinto.atlassian.net/wiki/spaces/ITA/pages/4132339714/IN-8242.+MS2+Digilocker+Fetch+Pan) |
| `swd`, `swd_indicator` | не пишем в `Contact.TSPanFatherFirstName`, `Contact.TSPanFatherMiddleName`, `Contact.TSPanFatherLastName` |

`name` пишется в `Contact.Name` одной строкой. Повторно резать его на first, middle и last не нужно.

### 7. [ClientService] статусы файла

Непустой `pan` означает, что PAN верифицирован. В `client.pan-file-upload` файл уходит только после скачивания. Бакет `pan-digilocker-documents`.

1. HTTP 200, `pan` не пустой, есть `result.details[].file` и `result.details[].xmlPanFile`. Оба файла в S3: `/contacts/{contactId}/documents/PanFile/{applicationId}.pdf` и `/contacts/{contactId}/documents/xmlPanFile/{applicationId}.xml`. Статус `ALL_FOUND`.
2. HTTP 200, `pan` не пустой, пришёл один из файлов. В S3 сохраняется он. Статус `PAN_FOUND`.
3. HTTP 200, `pan` не пустой, обоих файлов нет. В S3 ничего не кладётся. Статус `PARTIAL_FAILURE`.

Ссылка есть, но файл не скачался: статус `FAILED`. При непустом `pan` всё равно `Contact.TSPanSource = DigiLocker`.

`ALL_FOUND` добавляется к `pan_status` рядом с `PAN_FOUND`, `PARTIAL_FAILURE`, `NO_DOCUMENT_FOUND`, `FAILED`, `PROVIDER_ERROR`. В `pan_verification` сохраняется `name`.

### 8. Топик `client.pan-verify-log`

Топик уже есть. Добавляются `PanDetails.Name` и `PanStatus`.

| Поле | Когда заполнено |
| --- | --- |
| `PanDetails.Pan` | `pan` карточки |
| `PanDetails.Name` | `name` карточки |
| `PanDetails.Dob` | `dob` |
| `PanDetails.Gender` | `gender` |
| `PanStatus` | `ALL_FOUND`, `PAN_FOUND`, `PARTIAL_FAILURE`, `FAILED`, `NO_DOCUMENT_FOUND` или `PROVIDER_ERROR` |

Остальные поля контракта не меняются. `pan`, `name`, `dob`, телефон и почта маскируются, как в [IN-8242](https://infinto.atlassian.net/wiki/spaces/ITA/pages/4132339714/IN-8242.+MS2+Digilocker+Fetch+Pan).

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

### 9. [ClientService] запись в `Contact` из `client.pan-verify-log`

`Contact` обновляет потребитель `client.pan-verify-log`.

При `PanStatus` равном `ALL_FOUND`, `PAN_FOUND`, `PARTIAL_FAILURE` или `FAILED` и непустом `PanDetails.Pan`:

1. `Contact.TSID` = `PanDetails.Pan`.
2. `Contact.TSBirthDate` = `PanDetails.Dob`, если дата не пустая.
3. `Contact.Name` = `PanDetails.Name`, если строка не пустая. После этой записи [IN-9822](https://infinto.atlassian.net/wiki/spaces/ITA/pages/4324163884/IN-9822+Update+Data+Validation+Logic+on+the+PAN+Verification+Page) не затирает `Contact.Name`. Пустое `PanDetails.Name` оставляет имя Aadhaar.
4. `Contact.GenderId` = `CreatioConsts.Gender.Male` для `M` и `Male`, `CreatioConsts.Gender.Female` для `F` и `Female`. Другое значение `Contact.GenderId` не меняет.
5. `Contact.TSPanSource` = `DigiLocker`.

`Contact.TSPanFirstName`, `Contact.TSPanMiddleName`, `Contact.TSPanLastName` этот потребитель не меняет.

`ApplicationService` по тому же сообщению пишет `application.Pan` = `PanDetails.Pan`. До этого сообщения на ветке `confirmed = true` поле пустое: `in.*.client.panverification.done` из `GET /api/v1/pan/Surepass/{pan}/details` ушёл без `pan`.

### 10. Неуспех, `Contact.TSPanSource = Kong`

`Contact.TSPanSource = Kong`. `Contact.TSID`, `Contact.TSBirthDate`, `Contact.Name`, `Contact.GenderId` и `application.Pan` не меняются, если выполняется любое условие:

1. HTTP 200 и `code = NO_DOC_FOUND`. Статус `NO_DOCUMENT_FOUND`.
2. Нет элемента `result.details[]` с `doc_type = pan` или `pan` пустой.
3. `POST https://ind-verify.hyperverge.co/api/digilocker/docDetails` вернул 4xx, 5xx, timeout или другую техническую ошибку. Статус `PROVIDER_ERROR`.
4. Клиент не дал consent на PAN.

Имя Aadhaar, уже записанное по [IN-9822](https://infinto.atlassian.net/wiki/spaces/ITA/pages/4324163884/IN-9822+Update+Data+Validation+Logic+on+the+PAN+Verification+Page), остаётся. Проверку PAN дальше делает Kong.

## Приёмка

1. Экран ввода PAN тот же. `GET /gatewayservice/clients/api/v1/pan/Surepass/{pan}/details` вернул HTTP 200 с `confirmed = true`. Экран подтверждения не открывается, `POST /gatewayservice/clients/api/v1/pan/Surepass/save` не вызывается, мобильное приложение вызывает `nextStep`.
2. Surepass ответил HTTP 500. `GET /api/v1/pan/Surepass/{pan}/details` до ответа 500 для нового клиента закрывает шаг и отвечает 500. `GET /gatewayservice/clients/api/v1/pan/Surepass/{pan}/details` отвечает 200 с телом `{ "confirmed": true }`. Запись `iti_pan_integration` по заявке не создаётся, клиент не попадает в чёрный список.
3. `pan_status`, `aadhaar_seeding_status` или `category` не пришли или пустые. `GET /api/v1/pan/Surepass/{pan}/details` отвечает 500 и закрывает шаг так же. `GET /gatewayservice/clients/api/v1/pan/Surepass/{pan}/details` отвечает 200 с `confirmed = true` и только пришедшими полями, без `panStatus`. Запись `iti_pan_integration` по заявке не создаётся.
4. Surepass ответил 200, `pan_status`, `aadhaar_seeding_status` и `category` непустые. `GET /api/v1/pan/Surepass/{pan}/details` отвечает `GetPanDetailsResponseDto` без `confirmed`, по заявке есть запись `iti_pan_integration`. Экран подтверждения и `POST /api/v1/pan/Surepass/save` работают как сейчас. `Contact.TSPanSource = Surepass`. `POST https://ind-verify.hyperverge.co/api/digilocker/docDetails` не вызывается при включённом `EnablePanVerification`.
5. Повторное нажатие кнопки при том же ответе Surepass снова вызывает `GET /api/v1/pan/Surepass/{pan}/details`. `PanVerification` остаётся закрытым, заявка в Aadhaar verification, `application.Pan` пустой, `Contact` без изменений.
6. `nextStep` вызывается после ответа с `confirmed = true` и шаг не двигает.
7. Новый клиент на этой ветке: `POST /api/v1/Registration/CompleteStep/{contactId}` со шагом `PanStarted` и `in.*.client.panverification.done` без `pan` уходят из `GET /api/v1/pan/Surepass/{pan}/details`. `PanVerification` закрыт, заявка в Aadhaar verification, шаг `PanDone`. `application.Pan` пустой.
8. Записи `iti_pan_integration` нет, `EnablePanVerification` включён. `POST /client/digilocker/consent` вызывает `POST https://ind-verify.hyperverge.co/api/digilocker/docDetails`. Оба файла лежат в `/contacts/{contactId}/documents/PanFile/{applicationId}.pdf` и `/contacts/{contactId}/documents/xmlPanFile/{applicationId}.xml`. Статус `ALL_FOUND`, `Contact.TSPanSource = DigiLocker`. При выключенном `EnablePanVerification` вызова нет.
9. Пришёл только `result.details[].file` или только `result.details[].xmlPanFile`. Сохраняется один файл, статус `PAN_FOUND`, `Contact.TSPanSource = DigiLocker`.
10. `pan` не пустой, файлов нет. S3 пустой, статус `PARTIAL_FAILURE`, `Contact.TSPanSource = DigiLocker`. Клиент идёт дальше.
11. Файл по ссылке не скачался, `pan` не пустой. Статус `FAILED`, `Contact.TSPanSource = DigiLocker`, `Contact.TSID` записан.
12. Из `client.pan-verify-log` в `Contact` попали `TSID`, непустые `TSBirthDate` и `Name`, `GenderId` по `M` и `F`. `Contact.TSPanFatherFirstName`, `Contact.TSPanFatherMiddleName`, `Contact.TSPanFatherLastName` пустые. `Contact.TSPanFirstName`, `Contact.TSPanMiddleName`, `Contact.TSPanLastName` остались из [IN-9822](https://infinto.atlassian.net/wiki/spaces/ITA/pages/4324163884/IN-9822+Update+Data+Validation+Logic+on+the+PAN+Verification+Page). Повторный разбор имени Aadhaar не затирает `Contact.Name`.
13. В `client.pan-verify-log` есть `PanDetails.Name`. Пустое `PanDetails.Name` не очищает `Contact.Name`.
14. `PanDetails.Pan` записан в `Contact.TSID` и `application.Pan`.
15. `NO_DOCUMENT_FOUND`, пустой `pan`, `PROVIDER_ERROR` и отсутствие consent дают `Contact.TSPanSource = Kong`. `Contact.TSID`, `Contact.TSBirthDate`, `Contact.Name`, `Contact.GenderId` и `application.Pan` не меняются.
16. Ошибка PAN не меняет HTTP-ответ `POST /client/digilocker/consent` и не останавливает шаг.
