# Повторная верификация банковского счёта

Требование по [IN-9797](https://infinto.atlassian.net/browse/IN-9797). База: [BRD Bank Account Re-verification for Repeat Customers](https://infinto.atlassian.net/wiki/spaces/CBRD/pages/4312629257/Bank+Account+Re-verification+for+Repeat+Customers), эпик [IN-9702](https://infinto.atlassian.net/browse/IN-9702).

Новых методов нет. Меняются три существующих. В заголовке у такого метода стоит `[update]`.

Повторный клиент идёт на новый Penny Drop, если выполнено хотя бы одно условие:

- у сохранённого счёта пустое имя владельца (`bank_account.customer_name` равен `null` или состоит из пробелов);
- последняя успешная проверка старше границы 3 лет: `last_request_date` пустой либо `last_request_date <= UtcNow.AddYears(-3)`.

Имя из `Contact.Name`, `FSAccountHolderName` и логов Cashfree в `bank_account.customer_name` не подставляется. Новое имя появляется только из непустого `data.nameAtBank` успешного Penny Drop.

## [update] `GET /api/v1/application/AccountData`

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

## [update] `POST /api/v1/WishLoan`

Метод внутри вызывает `GetRepeatClientBank`. Сейчас для повторного клиента он закрывает шаг банка сохранённым `bank_account` (`IsActual = true`) и Cashfree не вызывается, в том числе при пустом `customer_name`.

Убираем закрытие шага этим старым результатом, если имя пустое или проверка старше границы 3 лет.

Добавляем в этих двух случаях:

- шаг банка остаётся открытым;
- ответ 400 с сообщением, что банковскую проверку нужно пройти заново. Это бизнес-ошибка, не 500.

Оставляем текущее поведение, когда имя заполнено и `last_request_date` строго моложе 3 лет: шаг закрывается сохранённым результатом, Cashfree не вызывается.

Мобильное приложение по ответу 400 открывает шаг BAV.

## [update] `POST /api/v1/Accounts`

Это метод Application Service из [IN-2732](https://infinto.atlassian.net/wiki/spaces/ITA/pages/2611118085/IN-2732+Changing+the+logic+of+requests+to+Cashfree). Мобильное приложение вызывает его с экрана `/bank_details`, когда клиент отправляет номер счёта, IFSC и банк. Дальше метод делает Penny Drop: `https://payout-api.cashfree.com/payout/v1.2/validation/bankDetails`.

1. Убираем развилку «этот же счёт уже сохранён как успешный». Сейчас так: статус `VALID` и текст `Bank Account details verified successfully` — в Cashfree не ходим и закрываем шаг старым результатом. Клиент уже открыл экран и отправил реквизиты, значит проверка нужна заново. Метод вызывает Cashfree, даже если номер счёта и IFSC не изменились. Свежий счёт с заполненным именем до этого экрана не доходит: шаг закрывает `POST /api/v1/WishLoan`.
2. После ответа Cashfree остаются обычные проверки: счёт живой, имя сходится, лимит попыток не выбран. 72 часа по-прежнему считают попытки, а не срок годности проверки.
3. Новый ответ неуспешный — старый успешный результат шаг не закрывает. До успешной проверки клиент к выдаче не переходит.
4. Ответ успешный, но `data.nameAtBank` нет или после `TrimNameAtBank` строка пустая. Шаг не закрываем, такое имя в `bank_account.customer_name` и в выдачу не пишем, следующим разом этот ответ не переиспользуем.
5. Ответ успешный и `data.nameAtBank` непустой. Пишем `bank_account.customer_name`, `last_request_date = UtcNow` и остальные поля ответа. Три года считаются заново от этой даты. В заявку и в выдачу уходит новое имя.

Массового перевызова текущего портфеля нет. Правило срабатывает на следующей заявке.

## Вне этого требования

`cashfree.subscriptions`, `upi_consent` и `upi_bank_account` не меняются.

## Приёмка

1. Актуальный счёт, имя заполнено, `last_request_date` моложе 3 лет. `GET /api/v1/application/AccountData` возвращает это имя в `clientName`. `POST /api/v1/WishLoan` закрывает шаг банка без нового Penny Drop. До экрана `/bank_details` и до `POST /api/v1/Accounts` клиент не доходит.
2. Имя пустое, `Contact.Name` заполнен. `GET /api/v1/application/AccountData` возвращает 200, номер счёта и IFSC, `"clientName": ""` и не записывает `Contact.Name` в `bank_account.customer_name`. Мобильное приложение открывает BAV. `POST /api/v1/WishLoan` возвращает 400 и шаг банка не закрывает.
3. Имя заполнено, `last_request_date` равен или старше 3 лет. `POST /api/v1/WishLoan` возвращает 400 и шаг банка не закрывает. `POST /api/v1/Accounts` вызывает Cashfree даже для того же счёта и IFSC.
4. `last_request_date` пустой. Та же повторная проверка, что в пункте 3.
5. Новый вызов `POST /api/v1/Accounts` вернул непустой `data.nameAtBank` и прошёл обычные проверки. Шаг закрыт, в `bank_account.customer_name` и в заявке новое имя, `last_request_date` обновлена.
6. Новый вызов успешен, но `data.nameAtBank` отсутствует или после `TrimNameAtBank` пустой. Шаг не закрыт, результат нельзя переиспользовать, пустое имя в выдачу не уходит.
