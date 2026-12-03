# PAN из DigiLocker

Вторая итерация [Update PAN Verification Flow](https://infinto.atlassian.net/wiki/spaces/CBRD/pages/4325507107/Update+PAN+Verification+Flow).

Клиент попадает сюда после технической ошибки Surepass. Этот путь описан в [первой итерации](pan-surepass-technical-error.md): экран подтверждения не показывается, `Contact` и `application.Pan` на шаге PAN не заполняются.

Вызов HyperVerge и статусы файла остаются как в [IN-8242](https://infinto.atlassian.net/wiki/spaces/ITA/pages/4132339714/IN-8242.+MS2+Digilocker+Fetch+Pan). Меняется то, какая ветка считается успешной, и что из ответа пишется в `Contact`.

Имя частями `TSPanFirstName`, `TSPanMiddleName`, `TSPanLastName` уже разбирается из имени Aadhaar по [IN-9822](https://infinto.atlassian.net/wiki/spaces/ITA/pages/4324163884/IN-9822+Update+Data+Validation+Logic+on+the+PAN+Verification+Page). Здесь это не переделываем.

## Общая схема

```mermaid
flowchart TD
    consent["Клиент подтвердил DigiLocker"] --> doc["POST /digilocker/docDetails"]
    doc -->|"есть номер PAN"| ok["PAN подтверждён<br/>PANsource = DigiLocker"]
    doc -->|"нет данных, ошибка или нет consent"| kong["PANsource = Kong<br/>номер и личные поля не трогаем"]
    ok --> files{"Файлы PAN"}
    files -->|"pdf и xml"| all["ALL_FOUND"]
    files -->|"только один"| one["PAN_FOUND"]
    files -->|"файлов нет"| partial["PARTIAL_FAILURE"]
    all --> crm["Contact: TSID, дата рождения,<br/>Name, GenderId<br/>application.Pan"]
    one --> crm
    partial --> crm
    kong --> journey["Клиент идёт дальше<br/>проверку PAN сделает Kong"]
    crm --> journey

    classDef start fill:#607d8b,color:#fff,stroke:#455a64
    classDef ok fill:#2e7d32,color:#fff,stroke:#1b5e20
    classDef tech fill:#ef6c00,color:#fff,stroke:#e65100
    class ok,all,one,partial,crm ok
    class doc,files,kong tech
    class consent,journey start
```

Зелёным отмечено успешное получение данных PAN. Файл и фотография для этого не нужны: `ALL_FOUND`, `PAN_FOUND` и `PARTIAL_FAILURE` все ведут в `PANsource = DigiLocker`. Оранжевым отмечен путь, где данных PAN нет. Тогда `PANsource = Kong`, а имя клиента остаётся тем, которое уже записано из Aadhaar.

## Как сейчас

1. После consent мобильное приложение вызывает `POST /client/digilocker/consent`. Внутри, параллельно с `/eAadhaarDetails`, при `EnablePanVerification = true` уходит `POST /digilocker/docDetails` с `pan = yes`, `panFile = yes`, `panXMLFile = yes`.
2. Ответ с карточкой PAN выглядит так. Поля `file` и `xmlPanFile` приходят ссылками на файлы и в этом объекте могут отсутствовать:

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

3. `IN-8242` уже описывает скачивание файла в S3, статусы и топик `client.pan-verify-log`. В контракте топика есть номер, дата рождения и пол. Поля `name` нет.
4. Имя отца в этом объекте нет. `swd` и `swd_indicator` не являются `TSPanFatherFirstName`, `TSPanFatherMiddleName` и `TSPanFatherLastName` и не будут ими.
5. По `IN-9822` после подтверждения DigiLocker имя Aadhaar уже раскладывается в `TSPanFirstName`, `TSPanMiddleName`, `TSPanLastName` и в `Name`. `Contact.TSID`, `TSBirthDate` и `GenderId` из карточки PAN сейчас не обновляются: на ветке технической ошибки Surepass они остались пустыми.

## Что делаем

### Новый флоу

```plantuml
@startuml
title PAN из DigiLocker: запись в Contact

actor "Клиент" as client
participant "Мобильное\nприложение" as app
participant "GatewayService" as gw
participant "ClientService" as cs
participant "HyperVerge" as hv
collections "S3" as s3
queue "client.pan-verify-log" as kafka
database "CRM Contact" as crm
participant "ApplicationService" as aps

client -> app: подтверждает DigiLocker
app -> gw: POST /client/digilocker/consent
gw -> cs: POST /client/digilocker/consent
cs -> hv: POST /digilocker/docDetails\npan, panFile, panXMLFile = yes
hv --> cs: HTTP 200 и карточка PAN

alt есть pdf и xml
  cs -> s3: оба файла
  cs -> cs: pan status = ALL_FOUND
else только один файл
  cs -> s3: тот файл, который пришёл
  cs -> cs: pan status = PAN_FOUND
else файлов нет, номер PAN есть
  cs -> cs: pan status = PARTIAL_FAILURE
end

cs -> kafka: Pan, Name, Dob, Gender,\nPanStatus, contactId
kafka -> cs: сообщение
cs -> crm: TSID, TSBirthDate, Name, GenderId\nTSPanSource = DigiLocker
note over crm
  TSPanFather* не пишем
  TSPanFirst/Middle/Last не трогаем
end note
cs -> aps: application.Pan = номер из карточки
app --> client: шаг продолжается

alt нет номера, ошибка провайдера или нет consent
  cs -> kafka: PanStatus без карточки PAN
  kafka -> cs: сообщение
  cs -> crm: TSPanSource = Kong
  note over crm: TSID, дата рождения,\nName и GenderId не меняем
end
@enduml
```

Как читается схема.

1. Клиент подтверждает DigiLocker. Запрос consent идёт как сейчас, и вместе с Aadhaar запрашивается карточка PAN.
2. Если в карточке есть номер PAN, верификация успешна. Оба файла дают `ALL_FOUND`, один файл даёт `PAN_FOUND`, отсутствие файлов даёт `PARTIAL_FAILURE`. Файлы, которые пришли, сохраняются в S3.
3. В `client.pan-verify-log` уходит карточка: номер, имя, дата рождения, пол и наш `PanStatus`.
4. Из этого сообщения в `Contact` пишутся `TSID`, `TSBirthDate`, `Name`, `GenderId` и `TSPanSource = DigiLocker`. Имя отца не пишется. Части имени из `IN-9822` не перезаписываются.
5. Номер из карточки записывается в `application.Pan`. Если он отличается от номера, который клиент вводил на шаге PAN, в контакте остаётся номер DigiLocker и личные поля из этой карточки.
6. Если номера нет, провайдер ответил ошибкой или consent на PAN не было, в контакт пишется только `TSPanSource = Kong`. Пустые поля карточки ничего не затирают. Клиент всё равно идёт дальше.

### 1. Когда запрашиваем карточку

`POST /digilocker/docDetails` вызывается из `POST /client/digilocker/consent` только если Surepass этот PAN не подтвердил: `TSPanSource` пустой. Так бывает после `save` с `surepassVerified: false`.

Если `TSPanSource` уже `Surepass`, карточку PAN не запрашиваем. Aadhaar на этом шаге обрабатывается как сейчас и от статуса PAN не зависит. Ошибка PAN не меняет ответ consent и не останавливает клиента.

Флаг `EnablePanVerification` включает этот вызов. Пока он выключен, поведение остаётся прежним.

### 2. [ClientService] разбор карточки PAN

Берём элемент `result.details[]`, у которого `doc_type = pan`. Данные PAN есть, если `pan` не пустой.

Из объекта читаем:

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

### 3. [ClientService] статусы файла

Все три статуса ниже означают, что PAN верифицирован. В топик `client.pan-file-upload` файл уходит только когда его скачали.

1. HTTP 200, данные PAN есть, пришли и `result.details[].file`, и `result.details[].xmlPanFile`. Оба файла скачиваются и кладутся в S3: pdf по пути `/contacts/{contactId}/documents/PanFile/{applicationId}.pdf`, xml по пути `/contacts/{contactId}/documents/xmlPanFile/{applicationId}.xml`, бакет `pan-digilocker-documents`. Статус `ALL_FOUND`.
2. HTTP 200, данные PAN есть, пришёл только один из этих файлов. Скачивается и сохраняется тот, который пришёл. Статус `PAN_FOUND`.
3. HTTP 200, данные PAN есть, обоих файлов нет. В S3 ничего не кладётся. Статус `PARTIAL_FAILURE`.

Если ссылка на файл есть, но скачать его не удалось, данные PAN всё равно считаются полученными. Статус файла `FAILED`, `TSPanSource` при непустом `pan` всё равно `DigiLocker`.

`ALL_FOUND` добавляется к списку `pan_status` рядом с уже описанными `PAN_FOUND`, `PARTIAL_FAILURE`, `NO_DOCUMENT_FOUND`, `FAILED` и `PROVIDER_ERROR`.

В `pan_verification` дополнительно сохраняется `name`.

### 4. Топик `client.pan-verify-log`

Топик уже есть. В `PanDetails` добавляется имя, которого в контракте не было, и наш статус:

| Поле | Когда заполнено |
| --- | --- |
| `PanDetails.Pan` | номер из карточки |
| `PanDetails.Name` | `name` из карточки |
| `PanDetails.Dob` | `dob` |
| `PanDetails.Gender` | `gender` |
| `PanStatus` | `ALL_FOUND`, `PAN_FOUND`, `PARTIAL_FAILURE`, `FAILED`, `NO_DOCUMENT_FOUND` или `PROVIDER_ERROR` |

Остальные поля контракта не меняются. Номер, имя, дата рождения, телефон и почта в логе маскируются, как уже требуется в `IN-8242`.

Пример успешного сообщения:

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

### 5. [ClientService] запись в Contact из топика

`Contact` обновляет потребитель `client.pan-verify-log`, не сам ответ HyperVerge.

При `PanStatus` равном `ALL_FOUND`, `PAN_FOUND`, `PARTIAL_FAILURE` или `FAILED`, если `PanDetails.Pan` не пустой:

- `TSID` = `PanDetails.Pan`
- `TSBirthDate` = `PanDetails.Dob`, если дата не пустая
- `Name` = `PanDetails.Name`, если строка не пустая
- `GenderId` = `CreatioConsts.Gender.Male` для `M` и `Male`, `CreatioConsts.Gender.Female` для `F` и `Female`
- `TSPanSource` = `DigiLocker`

Пустые `name`, `dob` и нераспознанный `gender` уже записанные значения не затирают. Имя, которое положил `IN-9822`, остаётся, если в карточке PAN имени нет.

`TSPanFirstName`, `TSPanMiddleName` и `TSPanLastName` этот потребитель не меняет.

### 6. Номер отличается от введённого

Номер, который клиент ввёл на шаге PAN, на ветке технической ошибки не лежит ни в `Contact.TSID`, ни в `application.Pan`. Для сравнения берётся номер из последнего `GET /api/v1/pan/Surepass/{pan}/details` этого контакта.

Если номер карточки другой, в `TSID` и в `application.Pan` остаётся номер DigiLocker. Вместе с ним записываются дата рождения, `Name` и `GenderId` из этой карточки. Старый введённый номер больше нигде не восстанавливается.

Если номера совпадают, запись та же: `TSID` и `application.Pan` получают этот номер, потому что после первой итерации они пустые.

`application.Pan` обновляет `ApplicationService` по тому же сообщению `client.pan-verify-log`, когда верификация успешна и `PanDetails.Pan` не пустой.

### 7. Неуспех, `PANsource = Kong`

`TSPanSource = Kong`, и личные поля не меняются, если выполняется любое из условий:

- HTTP 200 и `code = NO_DOC_FOUND`
- в ответе нет элемента с `doc_type = pan` или `pan` пустой
- `docDetails` вернул 4xx, 5xx, timeout или другую техническую ошибку, статус `PROVIDER_ERROR`
- клиент не дал consent на получение PAN

`TSID`, `TSBirthDate`, `Name`, `GenderId` и `application.Pan` в этих случаях не перезаписываются. Имя Aadhaar, уже сохранённое по `IN-9822`, остаётся именем клиента. Проверку PAN дальше делает Kong. Этот вызов здесь не описывается.

## Приёмка

1. Surepass подтвердил PAN, `TSPanSource = Surepass`. На consent вызов `docDetails` не уходит.
2. Surepass не подтвердил PAN. Consent запрашивает карточку. Оба файла скачиваются в свои пути S3, статус `ALL_FOUND`, `TSPanSource = DigiLocker`.
3. Пришёл только pdf или только xml. Сохраняется один файл, статус `PAN_FOUND`, `TSPanSource = DigiLocker`.
4. Номер PAN есть, файлов нет. S3 пустой, статус `PARTIAL_FAILURE`, `TSPanSource = DigiLocker`. Клиент не видит ошибку и идёт дальше.
5. Ссылку на файл скачать не удалось, номер PAN в карточке есть. Статус `FAILED`, `TSPanSource = DigiLocker`, `TSID` записан.
6. Из сообщения топика в контакт попали `TSID`, непустые `TSBirthDate` и `Name`, `GenderId` по `M`/`F`. `TSPanFatherFirstName`, `TSPanFatherMiddleName`, `TSPanFatherLastName` остались пустыми. `TSPanFirstName`, `TSPanMiddleName`, `TSPanLastName` остались теми, что записал `IN-9822`.
7. В `client.pan-verify-log` есть `PanDetails.Name`. Пустое имя в сообщении не очищает `Contact.Name`.
8. Номер карточки отличается от номера последнего `details`. `TSID` и `application.Pan` равны номеру карточки.
9. `NO_DOC_FOUND`, пустой `pan`, техническая ошибка и отсутствие consent дают `TSPanSource = Kong`. `TSID`, дата рождения, `Name`, `GenderId` и `application.Pan` не меняются.
10. Ошибка PAN не меняет HTTP-ответ consent по Aadhaar и не останавливает шаг.
