# Техническая ошибка Surepass на шаге PAN

Первая итерация [Update PAN Verification Flow](https://infinto.atlassian.net/wiki/spaces/CBRD/pages/4325507107/Update+PAN+Verification+Flow).

Экран ввода PAN не меняется. Меняется только то, как клиент проходит шаг, если Surepass недоступен. Получение PAN через DigiLocker в эту итерацию не входит: его делаем отдельно, по уже описанному [IN-8242](https://infinto.atlassian.net/wiki/spaces/ITA/pages/4132339714/IN-8242.+MS2+Digilocker+Fetch+Pan).

## Как сейчас

1. Клиент вводит номер PAN на текущем экране. Состав экрана не меняется.
2. Мобильное приложение вызывает [GatewayService] `GET /gatewayservice/clients/api/v1/pan/Surepass/{pan}/details`. Он проксирует в [ClientService] `GET /api/v1/pan/Surepass/{pan}/details` (`SurepassController`).
3. Если Surepass ответил HTTP 5xx, наружу этот статус не отдаётся. [ClientService] `SurepassService.GetPanDetails` считает любой неуспешный HTTP неуспехом, а [ClientService] `SurepassController` отвечает **404** `PanDetailsAreNotFound`, «There is no valid Pan response». Полей деталей PAN в этом ответе нет. Попытка к этому моменту уже списана.
4. Если ответ Surepass разобран успешно, метод отвечает 200 и `GetPanDetailsResponseDto`: номер, статус, имя, пол, `nameOnCard`.
5. На ответе 200 мобильное приложение показывает экран подтверждения: Name, Gender, PAN ID и кнопка OK.
6. После подтверждения мобильное приложение вызывает [ClientService] `POST /api/v1/pan/Surepass/save` (`SurepassController`). Снаружи путь [GatewayService] `POST /gatewayservice/clients/api/v1/pan/Surepass/save`. Обязательны `pan`, `fatherFirstName`, `fatherLastName` и `dob`. Без подтверждённой строки `iti_pan_parsed` метод отвечает 400.
7. [ClientService] `save` пишет в CRM `Contact` номер и имя из `iti_pan_parsed`, имя отца и дату рождения из тела запроса.
8. Для нового клиента [ClientService] `save` вызывает [ApplicationService] `POST /api/v1/Registration/CompleteStep/{contactId}` со шагом `PanStarted` и публикует `in.*.client.panverification.done` с `contactId` и `pan`.
9. [ApplicationService] `ClientRegistrationConsumer` по сообщению делает четыре действия:
    1. закрывает шаг `PanVerification`;
    2. пишет `message.Pan` в `application.Pan`;
    3. переводит заявку в Aadhaar verification, состояние `InProgress`;
    4. вызывает [ApplicationService] `POST /api/v1/Registration/CompleteStep/{contactId}` со шагом `PanDone`.
    Пункт 2 возможен только потому, что в сообщении есть номер. Пустое сообщение обновить заявку не может: писать нечего.
10. Поля `TSPanSource` в `Contact` нет.

## Что делаем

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

### 3. Что делает мобильное приложение

На HTTP 500 с `errorCode = TechnicalError` от [ClientService] `GET /api/v1/pan/Surepass/{pan}/details` приложение не показывает экран подтверждения и сразу вызывает

[GatewayService] `POST /gatewayservice/clients/api/v1/pan/Surepass/save`

с номером, который человек ввёл в поле, и признаком, что проверку Surepass надо пропустить:

```json
{
  "pan": "TESTQ1234Q",
  "surepassVerified": false
}
```

`fatherFirstName`, `fatherLastName`, `fatherMiddleName` и `dob` в этом вызове необязательны. Для обычного сохранения, без этого признака, они остаются обязательными, как сейчас.

### 4. [ClientService] `POST /api/v1/pan/Surepass/save` с `surepassVerified: false`

Метод принимает вызов только если последний `details` этого клиента завершился ответом 500 из пункта 2. Иначе отвечает 400 и шаг не закрывает.

На этом пути не ищем `iti_pan_parsed` и не создаём его. В `Contact` ничего из списка ниже не пишем. Эти данные появятся на следующем шаге:

- `TSID`
- `TSPanFirstName`, `TSPanMiddleName`, `TSPanLastName`
- `TSPanFatherFirstName`, `TSPanFatherMiddleName`, `TSPanFatherLastName`
- `TSBirthDate`
- `Name`
- `GenderId`

Сейчас `save` до смены шага не доходит, если нет подтверждённого `iti_pan_parsed`: сразу 400 «No confirmed pan found for current client». После 500 такой строки нет, поэтому текущий `save` шаг не двигает.

На новом пути, после проверки признака, метод для нового клиента делает только смену шага:

1. [ApplicationService] `POST /api/v1/Registration/CompleteStep/{contactId}` со шагом `PanStarted`. Вызов делает [ClientService].
2. [ClientService] публикует пустое сообщение в `in.*.client.panverification.done`: контакт и признак, без номера и без данных карты.

```json
{
  "contactId": "...",
  "surepassVerified": false
}
```

Номер из тела `save` в топик не кладётся и в заявку не пишется. Заявку им обновить нельзя.

[ApplicationService] `ClientRegistrationConsumer` на `surepassVerified: false` выполняет пункты 1, 3 и 4 из текущего разбора топика: закрывает `PanVerification`, переводит заявку в Aadhaar verification и вызывает [ApplicationService] `POST /api/v1/Registration/CompleteStep/{contactId}` со шагом `PanDone`. Пункт 2 не выполняет, `application.Pan` не меняет. Клиент уходит на DigiLocker.

Для клиента, который не новый, `PanStarted` и топик не вызываются. Так устроен текущий успешный `save`.

### 5. `Contact.PANsource`

В CRM `Contact` добавляем поле `TSPanSource`. Значения те же, что в BRD: `Surepass`, `DigiLocker`, `Kong`. Поле пустое, пока источник не определён.

Куда писать:

- Обычный успешный `save`, без признака пропуска: `TSPanSource = Surepass`. Это то же место, где `save` уже обновляет контакт, отдельный вызов не нужен.
- `save` с `surepassVerified: false`: поле не заполняем. На этом шаге известно только то, что Surepass не ответил. DigiLocker ещё впереди, и ставить `Kong` рано: по BRD `Kong` означает, что PAN не подтверждён и на стороне DigiLocker.
- Вторая итерация, обработка [ClientService] `POST /client/digilocker/consent`, внутри которого вызывается HyperVerge `POST /digilocker/docDetails`. Постановка: [IN-8242](https://infinto.atlassian.net/wiki/spaces/ITA/pages/4132339714/IN-8242.+MS2+Digilocker+Fetch+Pan). Там уже есть статус `pan_verification`. Успешные PAN-данные дают `DigiLocker`. `NO_DOCUMENT_FOUND`, техническая ошибка и отсутствие consent дают `Kong`.

## Вне этой итерации

[ClientService] `POST /client/digilocker/consent` и вызов HyperVerge `POST /digilocker/docDetails`, разбор PAN-файла, сравнение номера PAN и запись имени из DigiLocker. Флаг `EnablePanVerification` пока не включаем.

## Приёмка

1. Экран ввода PAN тот же. После HTTP 500 экран подтверждения с Name, Gender и PAN ID не открывается, следующим открывается DigiLocker.
2. Surepass ответил HTTP 5xx. [ClientService] `GET /api/v1/pan/Surepass/{pan}/details` отвечает 500 и `TechnicalError`, без полей деталей PAN. Попытка PAN не списана, клиент не попадает в чёрный список.
3. Surepass ответил 200 с валидным PAN. Ответ [ClientService] `GET /api/v1/pan/Surepass/{pan}/details`, экран подтверждения и [ClientService] `POST /api/v1/pan/Surepass/save` работают как сейчас. После `save` у контакта `TSPanSource = Surepass`.
4. Мобильное приложение после 500 вызывает [GatewayService] `POST /gatewayservice/clients/api/v1/pan/Surepass/save` с введённым PAN и `surepassVerified: false`, без имени отца и даты рождения. [ClientService] отвечает успехом.
5. На этом [ClientService] `POST /api/v1/pan/Surepass/save` поля `TSID`, части имени, имя отца, дата рождения, `Name`, `GenderId` и `TSPanSource` не меняются. Строка `iti_pan_parsed` не создаётся.
6. Для нового клиента [ClientService] вызывает [ApplicationService] `POST /api/v1/Registration/CompleteStep/{contactId}` со шагом `PanStarted` и публикует `in.*.client.panverification.done` без номера, с `surepassVerified: false`. [ApplicationService] `ClientRegistrationConsumer` закрывает `PanVerification`, переводит заявку в Aadhaar verification и вызывает `CompleteStep` со шагом `PanDone`. `application.Pan` остаётся прежним.
7. [ClientService] `POST /api/v1/pan/Surepass/save` с `surepassVerified: false` без предшествующего 500 от `details` отвечает 400, шаг PAN не закрывается.
