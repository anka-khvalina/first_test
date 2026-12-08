# Повторная верификация банковского счёта

Требование по [IN-9797](https://infinto.atlassian.net/browse/IN-9797). База: [BRD Bank Account Re-verification for Repeat Customers](https://infinto.atlassian.net/wiki/spaces/CBRD/pages/4312629257/Bank+Account+Re-verification+for+Repeat+Customers), эпик [IN-9702](https://infinto.atlassian.net/browse/IN-9702).

Новых методов нет. Меняются три существующих метода ApplicationService. В заголовке у такого метода стоит `[update]`. У каждого метода ниже подписано, какой сервис его вызывает и какой меняет логику.

Повторный клиент идёт на новый Penny Drop, если выполнено хотя бы одно условие:

- у сохранённого счёта пустое имя владельца (`bank_account.customer_name` равен `null` или состоит из пробелов);
- последняя успешная проверка старше границы 3 лет: `last_request_date` пустой либо `last_request_date <= UtcNow.AddYears(-3)`.

Имя из `Contact.Name`, `FSAccountHolderName` и логов Cashfree в `bank_account.customer_name` не подставляется. Новое имя появляется только из непустого `data.nameAtBank` успешного Penny Drop.

## [update] ApplicationService `GET /api/v1/application/AccountData`

| Сервис | Вызов |
| --- | --- |
| Мобильное приложение | вызывает GatewayService |
| GatewayService | `GET /application/api/v1/application/AccountData`. Проксирует в ApplicationService, свою логику не меняет |
| ApplicationService | `GET /api/v1/application/AccountData`. Здесь меняется логика |
| Cashfree | не вызывается |

Повторный клиент приходит в этот метод со своей строкой `bank_account`. Метод её не создаёт. Ответ 404, если строки нет, остаётся как сейчас и в эту доработку не входит.

Убираем:

- подстановку `Contact.Name` в `clientName`;
- запись `Contact.Name` в `bank_account.customer_name` перед ответом.

Добавляем:

- `clientName` читается только из `bank_account.customer_name` этой строки;
- имя в счёте есть: `clientName` равен `customer_name`;
- имя пустое (`null` или пробел): в ответе `"clientName": ""`, поле остаётся в JSON.

Оставляем номер счёта, IFSC и остальные поля ответа.

Мобильное приложение на пустой `clientName` открывает шаг BAV, даже если номер счёта и IFSC уже есть.

## [update] ApplicationService `POST /api/v1/WishLoan`

| Сервис | Вызов |
| --- | --- |
| Мобильное приложение | вызывает GatewayService |
| GatewayService | `POST /application/api/v1/WishLoan`. Проксирует в ApplicationService, свою логику не меняет |
| ApplicationService | `POST /api/v1/WishLoan`. Здесь меняется логика. Внутри метод вызывает `GetRepeatClientBank` |
| Cashfree | не вызывается |

Сейчас для повторного клиента `GetRepeatClientBank` закрывает шаг банка сохранённым `bank_account` (`IsActual = true`) и Cashfree не вызывается, в том числе при пустом `customer_name`.

Убираем закрытие шага этим старым результатом, если имя пустое или проверка старше границы 3 лет.

Добавляем в этих двух случаях:

- шаг банка остаётся открытым;
- ответ 400 с сообщением, что банковскую проверку нужно пройти заново. Это бизнес-ошибка, не 500.

Оставляем текущее поведение, когда имя заполнено и `last_request_date` строго моложе 3 лет: шаг закрывается сохранённым результатом, Cashfree не вызывается.

Мобильное приложение по ответу 400 открывает шаг BAV.

## [update] ApplicationService `POST /api/v1/Accounts`

Это метод ApplicationService из [IN-2732](https://infinto.atlassian.net/wiki/spaces/ITA/pages/2611118085/IN-2732+Changing+the+logic+of+requests+to+Cashfree).

| Сервис | Вызов |
| --- | --- |
| Мобильное приложение | с экрана `/bank_details` вызывает GatewayService и передаёт номер счёта, IFSC и банк |
| GatewayService | `POST /application/api/v1/Accounts`. Проксирует в ApplicationService, свою логику не меняет. Ответ ApplicationService отдаёт мобиле как есть |
| ApplicationService | `POST /api/v1/Accounts`. Здесь меняется логика |
| Cashfree | `GET https://payout-api.cashfree.com/payout/v1.2/validation/bankDetails`. Вызывает ApplicationService |

Мобильное приложение ответ Cashfree не видит. Ему приходит только ответ ApplicationService, который GatewayService отдаёт без изменений. Новых кодов нет: мобила реагирует на те же HTTP и `code`, что и сейчас.

### Ответ Cashfree

ApplicationService читает у Cashfree `accountStatus`, `message` и `data.nameAtBank`. HTTP Cashfree в ответ мобиле не копируется.

- Проверка прошла: HTTP 200, `accountStatus = VALID`, `message = Bank Account details verified successfully`, `data.nameAtBank` после `Trim()` непустой.
- Бизнес-отказ. Чаще всего тоже HTTP 200: `accountStatus` равен `INVALID` или `UNABLE_TO_VALIDATE`, либо `VALID` с другим `message`. Сюда входит `Bank Account is valid but Name at Bank is unavailable`.
- Имени нет: HTTP 200, `accountStatus = VALID`, `message` успешный, но `data.nameAtBank` нет или после `Trim()` строка пустая.
- Вызов сорвался: HTTP 4xx/5xx или тело со `status = ERROR`. Это технический сбой вызова, не бизнес-отказ.

### Ответ мобиле

Шаг банка закрывается только этим ответом нашего метода, HTTP 200:

```json
{
  "code": "Bank Account Validation Successful",
  "message": "Bank Account details verified successfully"
}
```

Мобила по `code = Bank Account Validation Successful` уходит с `/bank_details`. В примере IN-2732 у этого успеха в логе тоже стоит `statusCode: 400`: это скопированный конверт ошибки, одна и та же дата и `content-length`. На него не опираемся.

Бизнес-отказ, шаг не закрывается. HTTP 400:

```json
{
  "code": "BankAccountValidationFailed",
  "message": "<текст из cashfree_message_settings.response_message>"
}
```

Текст `message` берётся из `cashfree_message_settings` по паре `accountStatus` и `message` Cashfree. Пары в таблице нет — пишем `Please use your other bank account`. Мобила остаётся на `/bank_details` и показывает этот `message`.

Технический сбой, шаг не закрывается. HTTP 500, текст `Exception has been thrown during account validation`. Мобила остаётся на шаге.

Лимит попыток за 72 часа остаётся текущим ответом метода. Отдельный код для этой доработки не добавляется.

### Что меняем

1. Убираем развилку «этот же счёт уже сохранён как успешный». Сейчас при `account_status = VALID` и `verification_message = Bank Account details verified successfully` ApplicationService в Cashfree не ходит и отдаёт мобиле HTTP 200 со старым результатом. Клиент уже открыл экран и отправил реквизиты, значит проверка нужна заново. ApplicationService вызывает Cashfree, даже если номер счёта и IFSC не изменились. Свежий счёт с заполненным именем до этого экрана не доходит: шаг закрывает ApplicationService в `POST /api/v1/WishLoan`.
2. После ответа Cashfree остаются текущие проверки: счёт живой, имя сходится, лимит попыток не выбран. 72 часа по-прежнему считают попытки, а не срок годности проверки. Новых кодов эти проверки не добавляют. Неуспех по ним — HTTP 400 с `BankAccountValidationFailed`.
3. Новый Penny Drop не прошёл, а в базе ещё лежит старый успешный счёт. Мобила получает тот же ответ, что и сейчас при неуспешной проверке: HTTP 400 с `BankAccountValidationFailed` или HTTP 500. Успешное тело со старой строки в этот ответ не подставляется, сообщение в `application.bankaccount` не отправляется, шаг не закрывается. `last_request_date` старой успешной строки на этом ответе не обновляется. До HTTP 200 с `code = Bank Account Validation Successful` клиент к выдаче не переходит.
4. Cashfree вернул HTTP 200 и успешные `accountStatus` с `message`, но `data.nameAtBank` нет или после `Trim()` строка пустая. Мобиле отдаём HTTP 400, `code = BankAccountValidationFailed`, `message = Please use your other bank account`. Шаг не закрываем. `bank_account.customer_name` не пишем, пустое имя в заявку и в выдачу не кладём. Строку успешной не помечаем: `verification_message` не равен `Bank Account details verified successfully`, `last_request_date` как дату успешной проверки не обновляем. Следующая заявка этот ответ как успешный не переиспользует.
5. Cashfree вернул HTTP 200, `accountStatus = VALID`, `message = Bank Account details verified successfully`, `data.nameAtBank` после `Trim()` непустой, обычные проверки пройдены. Мобиле отдаём HTTP 200 и `code = Bank Account Validation Successful`. Пишем `bank_account.customer_name` из `data.nameAtBank`, `last_request_date = UtcNow`, `account_status`, `verification_message` и остальные поля так же, как при текущем успешном Penny Drop. Три года считаются заново от этой даты. В заявку и в выдачу уходит это имя.

Массового перевызова текущего портфеля нет. Правило срабатывает на следующей заявке.

## Вне этого требования

`cashfree.subscriptions`, `upi_consent` и `upi_bank_account` не меняются.

`GET /api/v1/application/application/nextstep/{currentScreen}` не меняется. Для повторного клиента он уже отдаёт экран `bank_details`, пока заявка в статусе PennyDrop verification. Срок 3 лет и пустое имя проверяет ApplicationService в `POST /api/v1/WishLoan`: шаг не закрывается, и NextStep остаётся на `bank_details` по текущей таблице экранов.

## Приёмка

1. Актуальный счёт, имя заполнено, `last_request_date` моложе 3 лет. ApplicationService `GET /api/v1/application/AccountData` возвращает это имя в `clientName`. ApplicationService `POST /api/v1/WishLoan` закрывает шаг банка без нового Penny Drop. До экрана `/bank_details` и до `POST /api/v1/Accounts` клиент не доходит.
2. Имя пустое, `Contact.Name` заполнен. ApplicationService `GET /api/v1/application/AccountData` возвращает 200, номер счёта и IFSC, `"clientName": ""` и не записывает `Contact.Name` в `bank_account.customer_name`. Мобильное приложение открывает BAV. ApplicationService `POST /api/v1/WishLoan` возвращает 400 и шаг банка не закрывает.
3. Имя заполнено, `last_request_date` равен или старше 3 лет. ApplicationService `POST /api/v1/WishLoan` возвращает 400 и шаг банка не закрывает. ApplicationService `POST /api/v1/Accounts` вызывает Cashfree даже для того же счёта и IFSC.
4. `last_request_date` пустой. Та же повторная проверка, что в пункте 3.
5. Cashfree вернул HTTP 200, `accountStatus = VALID`, `message = Bank Account details verified successfully` и непустой `data.nameAtBank`. Мобила получает HTTP 200 и `code = Bank Account Validation Successful`. Шаг закрыт, в `bank_account.customer_name` и в заявке новое имя, `last_request_date` обновлена.
6. Cashfree вернул HTTP 200 и успешный `message`, но `data.nameAtBank` отсутствует или после `Trim()` пустой. Мобила получает HTTP 400, `code = BankAccountValidationFailed`, `message = Please use your other bank account`. Шаг не закрыт, `customer_name` не записан, строка не помечена успешной.
7. В базе лежит старый успешный счёт, новый вызов Cashfree — бизнес-отказ. Мобила получает HTTP 400 с `BankAccountValidationFailed`, не успешный `code`. Шаг не закрыт, `last_request_date` старой строки не обновлён.
8. Вызов Cashfree завершился HTTP 4xx/5xx. Мобила получает HTTP 500. Старый успешный счёт шаг не закрывает.
