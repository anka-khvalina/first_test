# Повторная верификация банковского счёта

Требование по [IN-9797](https://infinto.atlassian.net/browse/IN-9797). База: [BRD Bank Account Re-verification for Repeat Customers](https://infinto.atlassian.net/wiki/spaces/CBRD/pages/4312629257/Bank+Account+Re-verification+for+Repeat+Customers), эпик [IN-9702](https://infinto.atlassian.net/browse/IN-9702).

Новых методов нет. Меняются три существующих. В заголовке у такого метода стоит `[update]`.

Повторный клиент идёт на новый Penny Drop, если выполнено хотя бы одно условие:

- у сохранённого счёта пустое имя владельца (`bank_account.customer_name` равен `null` или состоит из пробелов);
- последняя успешная проверка старше границы 3 лет: `last_request_date` пустой либо `last_request_date <= UtcNow.AddYears(-3)`.

Имя из `Contact.Name`, `FSAccountHolderName` и логов Cashfree в `bank_account.customer_name` не подставляется. Новое имя появляется только из непустого `data.nameAtBank` успешного Penny Drop.

## [update] `GET /api/v1/application/AccountData`

Сейчас `clientName` может быть взят из `Contact.Name`. Если актуального счёта нет, метод создаёт `bank_account` из старой заявки и `Contact.Name`.

Убираем:

- подстановку `Contact.Name` в `clientName`;
- запись `Contact.Name` в `bank_account.customer_name` перед ответом;
- создание `bank_account` из старой заявки и `Contact.Name`, когда актуального счёта нет.

Добавляем:

- `clientName` читается только из `bank_account.customer_name`;
- имя в счёте есть: `clientName` равен `customer_name`;
- имя пустое (`null` или пробел): в ответе `"clientName": ""`, поле остаётся в JSON;
- актуального счёта нет: ответ 404, строка `bank_account` не создаётся.

Оставляем номер счёта, IFSC и остальные поля ответа.

Мобильное приложение на пустой `clientName` и на 404 открывает шаг BAV, даже если номер счёта и IFSC уже есть.

## [update] `POST /api/v1/WishLoan`

Метод внутри вызывает `GetRepeatClientBank`. Сейчас для повторного клиента он закрывает шаг банка сохранённым `bank_account` (`IsActual = true`) и Cashfree не вызывается, в том числе при пустом `customer_name`.

Убираем закрытие шага этим старым результатом, если имя пустое или проверка старше границы 3 лет.

Добавляем в этих двух случаях:

- шаг банка остаётся открытым;
- ответ 400 с сообщением, что банковскую проверку нужно пройти заново. Это бизнес-ошибка, не 500.

Оставляем текущее поведение, когда имя заполнено и `last_request_date` строго моложе 3 лет: шаг закрывается сохранённым результатом, Cashfree не вызывается.

Мобильное приложение по ответу 400 открывает шаг BAV.

## [update] `POST /api/v1/accounts`

Метод: `AccountsController.ProcessBankAccount`. Сюда клиент отправляет номер счёта и IFSC. Сейчас, если такой счёт уже сохранён как `VALID` с сообщением `Bank Account details verified successfully`, Cashfree не вызывается и шаг закрывается старым результатом.

Убираем это переиспользование, если имя пустое или проверка старше границы 3 лет.

Добавляем в этих двух случаях вызов Cashfree `https://payout-api.cashfree.com/payout/v1.2/validation/bankDetails`, даже если номер счёта и IFSC не изменились.

Оставляем:

- переиспользование без Cashfree, когда имя заполнено и `last_request_date` строго моложе 3 лет;
- обычные проверки после вызова: валидность счёта, сверка имени, лимит попыток;
- окно 72 часов считает попытки, не срок действия проверки.

Если новый вызов неуспешен, старый результат шаг не закрывает. До успешной проверки клиент к выдаче не переходит.

### Пустой `data.nameAtBank` в этом же методе

Убираем сохранение пустого имени как пригодного `bank_account.customer_name` и передачу его в выдачу.

Добавляем: успешный ответ Cashfree, в котором `data.nameAtBank` отсутствует или после `TrimNameAtBank` становится пустым, шаг не закрывает. Такой результат нельзя переиспользовать.

После успеха с непустым `data.nameAtBank` метод пишет `bank_account.customer_name`, `last_request_date = UtcNow` и остальные поля ответа. Срок 3 года считается заново от этой даты. В заявку и дальше в выдачу уходит это новое имя.

Массового перевызова текущего портфеля нет. Правило срабатывает на следующей заявке.

## Вне этого требования

`cashfree.subscriptions`, `upi_consent` и `upi_bank_account` не меняются.

## Приёмка

1. Актуальный счёт, имя заполнено, `last_request_date` моложе 3 лет. `GET /api/v1/application/AccountData` возвращает это имя в `clientName`. `POST /api/v1/WishLoan` закрывает шаг банка без нового Penny Drop. Повторный `POST /api/v1/accounts` с тем же счётом и IFSC Cashfree не вызывает.
2. Имя пустое, `Contact.Name` заполнен. `GET /api/v1/application/AccountData` возвращает 200, номер счёта и IFSC, `"clientName": ""` и не записывает `Contact.Name` в `bank_account.customer_name`. Мобильное приложение открывает BAV. `POST /api/v1/WishLoan` возвращает 400 и шаг банка не закрывает.
3. Имя заполнено, `last_request_date` равен или старше 3 лет. `POST /api/v1/WishLoan` возвращает 400 и шаг банка не закрывает. `POST /api/v1/accounts` вызывает Cashfree даже для того же счёта и IFSC.
4. `last_request_date` пустой. Та же повторная проверка, что в пункте 3.
5. Актуального счёта нет. `GET /api/v1/application/AccountData` отвечает 404 и не создаёт строку `VALID` из старой заявки. Клиент проходит ввод счёта и Penny Drop.
6. Новый вызов `POST /api/v1/accounts` вернул непустой `data.nameAtBank` и прошёл обычные проверки. Шаг закрыт, в `bank_account.customer_name` и в заявке новое имя, `last_request_date` обновлена.
7. Новый вызов успешен, но `data.nameAtBank` отсутствует или после `TrimNameAtBank` пустой. Шаг не закрыт, результат нельзя переиспользовать, пустое имя в выдачу не уходит.
