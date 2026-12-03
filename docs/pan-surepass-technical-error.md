# Техническая ошибка Surepass на шаге PAN

Первая итерация [Update PAN Verification Flow](https://infinto.atlassian.net/wiki/spaces/CBRD/pages/4325507107/Update+PAN+Verification+Flow).

Экран ввода PAN не меняется. Меняется только то, как клиент проходит шаг, если Surepass недоступен. Получение PAN через DigiLocker в эту итерацию не входит: его делаем отдельно, по уже описанному [IN-8242](https://infinto.atlassian.net/wiki/spaces/ITA/pages/4132339714/IN-8242.+MS2+Digilocker+Fetch+Pan).

## Как сейчас

1. Клиент вводит номер PAN на текущем экране. Состав экрана не меняется.
2. Мобильное приложение вызывает `GET /api/v1/pan/Surepass/{pan}/details`.
3. Если Surepass ответил HTTP 5xx, наружу этот статус не отдаётся. `SurepassService.GetPanDetails` считает любой неуспешный HTTP неуспехом, а `SurepassController` отвечает **404** `PanDetailsAreNotFound`, «There is no valid Pan response». Полей деталей PAN в этом ответе нет. Попытка к этому моменту уже списана.
4. Если ответ Surepass разобран успешно, метод отвечает 200 и `GetPanDetailsResponseDto`: номер, статус, имя, пол, `nameOnCard`.
5. На ответе 200 мобильное приложение показывает экран подтверждения: Name, Gender, PAN ID и кнопка OK.
6. После подтверждения мобильное приложение вызывает `POST /api/v1/pan/Surepass/save`. Обязательны `pan`, `fatherFirstName`, `fatherLastName` и `dob`. Без подтверждённой строки `iti_pan_parsed` метод отвечает 400.
7. `save` пишет в `Contact` номер и имя из `iti_pan_parsed`, имя отца и дату рождения из тела запроса.
8. Для нового клиента `save` вызывает `CompleteStep/{contactId}/PanStarted` и публикует `in.*.client.panverification.done` с `contactId` и `pan`.
9. Потребитель топика закрывает шаг `PanVerification`, пишет PAN в заявку, переводит заявку в Aadhaar verification и вызывает `CompleteStep` со шагом `PanDone`.
10. Поля `TSPanSource` в `Contact` нет.

## Что делаем

### 1. Экран

Поля и ввод номера PAN остаются. Экран подтверждения после ответа Surepass на этом сценарии не показываем: мобильное приложение сразу открывает шаг DigiLocker.

### 2. `GET /api/v1/pan/Surepass/{pan}/details`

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

На HTTP 500 с `errorCode = TechnicalError` от `details` приложение не показывает экран подтверждения и сразу вызывает

`POST /gatewayservice/clients/api/v1/pan/Surepass/save`

с номером, который человек ввёл в поле, и признаком, что проверку Surepass надо пропустить:

```json
{
  "pan": "TESTQ1234Q",
  "surepassVerified": false
}
```

`fatherFirstName`, `fatherLastName`, `fatherMiddleName` и `dob` в этом вызове необязательны. Для обычного сохранения, без этого признака, они остаются обязательными, как сейчас.

### 4. `POST /api/v1/pan/Surepass/save` с `surepassVerified: false`

Метод принимает вызов только если последний `details` этого клиента завершился ответом 500 из пункта 2. Иначе отвечает 400 и шаг не закрывает.

На этом пути не ищем `iti_pan_parsed` и не создаём его. В `Contact` ничего из списка ниже не пишем. Эти данные появятся на следующем шаге:

- `TSID`
- `TSPanFirstName`, `TSPanMiddleName`, `TSPanLastName`
- `TSPanFatherFirstName`, `TSPanFatherMiddleName`, `TSPanFatherLastName`
- `TSBirthDate`
- `Name`
- `GenderId`

Для нового клиента дальше делаем то же, что успешный `save` делает сегодня:

1. `CompleteStep/{contactId}/PanStarted`
2. Сообщение в `in.*.client.panverification.done`

Сообщение без имени и без данных карты. В нём контакт, номер PAN из поля и признак, что Surepass проверку не выполнил:

```json
{
  "contactId": "...",
  "pan": "TESTQ1234Q",
  "surepassVerified": false
}
```

Номер в сообщении нужен: потребитель топика пишет `application.Pan` и по контакту находит заявку. Признак `surepassVerified: false` значит, что PAN через Surepass не верифицирован.

Потребитель по этому сообщению, как и сейчас, закрывает шаг `PanVerification`, переводит заявку на Aadhaar verification и вызывает `CompleteStep` со шагом `PanDone`. Клиент уходит на DigiLocker.

Для клиента, который не новый, `PanStarted` и топик не вызываются. Так устроен текущий успешный `save`.

### 5. `Contact.PANsource`

В CRM `Contact` добавляем поле `TSPanSource`. Значения те же, что в BRD: `Surepass`, `DigiLocker`, `Kong`. Поле пустое, пока источник не определён.

Куда писать:

- Обычный успешный `save`, без признака пропуска: `TSPanSource = Surepass`. Это то же место, где `save` уже обновляет контакт, отдельный вызов не нужен.
- `save` с `surepassVerified: false`: поле не заполняем. На этом шаге известно только то, что Surepass не ответил. DigiLocker ещё впереди, и ставить `Kong` рано: по BRD `Kong` означает, что PAN не подтверждён и на стороне DigiLocker.
- Вторая итерация, обработка `POST /digilocker/docDetails` из [IN-8242](https://infinto.atlassian.net/wiki/spaces/ITA/pages/4132339714/IN-8242.+MS2+Digilocker+Fetch+Pan): там уже есть статус `pan_verification`. Успешные PAN-данные дают `DigiLocker`. `NO_DOCUMENT_FOUND`, техническая ошибка и отсутствие consent дают `Kong`.

## Вне этой итерации

Вызов `POST /digilocker/docDetails`, разбор PAN-файла, сравнение номера PAN и запись имени из DigiLocker. Флаг `EnablePanVerification` пока не включаем.

## Приёмка

1. Экран ввода PAN тот же. После HTTP 500 экран подтверждения с Name, Gender и PAN ID не открывается, следующим открывается DigiLocker.
2. Surepass ответил HTTP 5xx. `details` отвечает 500 и `TechnicalError`, без полей деталей PAN. Попытка PAN не списана, клиент не попадает в чёрный список.
3. Surepass ответил 200 с валидным PAN. Ответ `details`, экран подтверждения и `save` работают как сейчас. После `save` у контакта `TSPanSource = Surepass`.
4. Мобильное приложение после 500 вызывает `save` с введённым PAN и `surepassVerified: false`, без имени отца и даты рождения. Метод отвечает успехом.
5. На этом `save` поля `TSID`, части имени, имя отца, дата рождения, `Name`, `GenderId` и `TSPanSource` не меняются. Строка `iti_pan_parsed` не создаётся.
6. Для нового клиента уходят `PanStarted` и сообщение `panverification.done` с введённым PAN и `surepassVerified: false`. Шаг `PanVerification` закрывается, заявка переходит к Aadhaar, фиксируется `PanDone`.
7. `save` с `surepassVerified: false` без предшествующего 500 от `details` отвечает 400, шаг PAN не закрывается.
