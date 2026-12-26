# Changelog

Все значимые изменения этого проекта документируются в этом файле.

Формат основан на [Keep a Changelog](https://keepachangelog.com/ru/1.1.0/),
версии следуют [Semantic Versioning](https://semver.org/lang/ru/).

## [0.29.1] - 2026-12-26

Синхронизация снимка OpenAPI Seller API от 26 декабря 2026 с обновлением Ozon от 25 декабря 2026.

Пути: 498 → 498 (+0 / −0). Схемы: 2391 → 2391 (+0 / −0).
Рантайм клиента не менялся (`http-methods` без изменений).

### Changed

- В примерах JSON хост ссылок сменился с `ir-11.ozone.ru` на `ir.ozone.ru`. Типы полей не менялись.
  - `/v1/description-category/attribute/values`: `picture`;
  - `/v4/product/info/attributes`: `primary_image` и `images`;
  - `/v1/posting/fbs/package-label/get`: `file_url`;
  - `/v1/report/info` и `/v1/report/list`: `file`.

### Notes

- Пункты обновления от 25 декабря про `tariffication_fact` и `tariffication_tariffs` уже вошли в 0.29.0. В этом снимке поля есть в ответах `/v4/posting/fbs/unfulfilled/list`, `/v4/posting/fbs/list` и `/v3/posting/fbs/get`; типы не менялись.
- Смена хоста в примерах в обновлении от 25 декабря не названа.

## [0.29.0] - 2026-12-25

Синхронизация снимка OpenAPI Seller API от 25 декабря 2026 с обновлениями Ozon от 22 и 25 декабря 2026.

Пути: 498 → 498 (+0 / −0). Схемы: 2382 → 2391 (+9 / −0).
Рантайм клиента не менялся (`http-methods` без изменений).

### Added

- Необязательные `tariffication_fact` и `tariffication_tariffs` в ответах отправлений FBS.
  - `postings.tariffication_fact` и `postings.tariffication_tariffs` в ответах `/v4/posting/fbs/unfulfilled/list` и `/v4/posting/fbs/list`;
  - `result.tariffication_fact` и `result.tariffication_tariffs` в ответе `/v3/posting/fbs/get`.
  `tariffication_fact` — информация о фактической тарификации. Поля необязательные: `defect_types` (`string[]`, типы дефектов отправления, за которые начислили штраф), `extra_discount_rate` (`number | null`, дополнительная скидка за раннюю отгрузку в процентах; если `null`, дополнительной скидки нет), `min_comission` (`amount`, `currency` — минимальная сумма тарификации), `tariff_rate` (`number`, процент тарификации), `tariff_type` (`string`).
  `tariffication_tariffs` — информация о предварительной тарификации. Поля необязательные: `base_tariff` (`amount` с `amount` и `currency`, `tariff_rate`, `tariff_type`: `sla_discount` — скидка, `sla_no_discount` — нет скидки, `sla_comission` — комиссия) и `extra_discount` (`amount`, `deadline_at` `date-time`, `tariff_rate` — дополнительная скидка в процентах).
- Необязательный `language` в запросах `/v1/fbp/act-from/create` и `/v1/fbp/act-from/get`. Значения: `RU` — русский, `EN` — английский, `TR` — турецкий, `ZH_HANS` — китайский. По умолчанию `RU`. Обязательные поля запросов не менялись: `supply_id` у create, `file_uuid` у get.

### Changed

- В примерах JSON хост ссылок сменился с `ir.ozone.ru` на `ir-11.ozone.ru`. Типы полей не менялись.
  - `/v1/description-category/attribute/values`: `picture`;
  - `/v4/product/info/attributes`: `primary_image` и `images`;
  - `/v1/posting/fbs/package-label/get`: `file_url`;
  - `/v1/report/info` и `/v1/report/list`: `file`.

### Notes

- Все пункты обновлений от 22 и 25 декабря отражены в снимке.
- Смена хоста в примерах в обновлениях от 22 и 25 декабря не названа.
- В описании `base_tariff.tariff_type` значение комиссии записано как `sla_comission`. В примерах ответов стоит `sla_commission`. Тип поля остаётся `string`.
- У `tariffication_fact.tariff_type` перечень значений в описании не задан. В примерах используется `sla_commission`.

## [0.28.0] - 2026-12-18

Синхронизация снимка OpenAPI Seller API от 18 декабря 2026 с обновлениями Ozon от 14 и 17 декабря 2026.

Пути: 500 → 498 (+0 / −2). Схемы: 2395 → 2382 (+0 / −13).
Рантайм клиента не менялся (`http-methods` без изменений).

### Removed

- Инструмент «Скидка от количества» отключён. Замены в обновлении нет.
  - `POST /v1/product/stairway-discount/by-quantity/get` — информация о скидке. Запрос: обязательный `skus` (`string[]`). Ответ: `stairways` (`enabled`, `sku`, `stairway.steps` с `discount`, `quantity`, `step`, `status`: `IN_PROCESS`, `ERROR`, `SUCCESS`).
  - `POST /v1/product/stairway-discount/by-quantity/set` — установить или удалить скидку. Запрос: обязательный `stairways` (`enabled`, `sku`, `stairway.steps` с обязательными `discount`, `quantity`, `step`), необязательный `suppress_warnings`. Ответ: `accepted`, `errors`, `warnings`.

### Changed

- В описании `accruals.posting.products.commission.bonus` ответа `/v1/finance/accrual/by-day` добавлено: если дата в запросе позже 1 декабря 2026 года, вернётся `null`. Тип поля остаётся необязательный `money.MoneyBonus` (`amount`, `currency`).
- В описании `cashflows.returns.amount_details.points_for_discounts` и `cashflows.sales.amount_details.points_for_discounts` ответа `/v1/finance/balance` добавлено то же условие по периоду запроса. Тип обоих полей остаётся необязательный `string`.
- В описании `supply_check_lists.edit_deadline_expire_rule.satisfied` ответа `/v1/cargoes/rules/get` значение `true` означает, что крайний срок для редактирования уже наступил. Прежняя формулировка: крайний срок не наступил. Тип поля остаётся необязательный `boolean`.

### Breaking

- Вызовы `/v1/product/stairway-discount/by-quantity/get` и `/v1/product/stairway-discount/by-quantity/set` больше не входят в карту типов. Вместе с путями удалены 13 схем этих методов, включая `StatusEnum` (`IN_PROCESS`, `ERROR`, `SUCCESS`) и `ErrorData`. Замены нет.

### Notes

- Смена формулировки `satisfied` у `/v1/cargoes/rules/get` в обновлениях от 14 и 17 декабря не названа.
- В описаниях `bonus` и `points_for_discounts` указан `null`, в сгенерированном типе `null` не добавлен.
- `npm audit fix` закрыл критическую уязвимость dev-зависимости `vite` 8.3.5 (GHSA-p4f5-76q4-ffq7, удалённое выполнение кода на dev-сервере, открытом в сеть). В lockfile `vite` 8.4.4 и `rolldown` 1.5.1; вместе с ними обновлены `postcss` до 8.5.35 и `source-map-js` до 1.3.0. В публикуемый пакет эти зависимости не входят.

## [0.27.2] - 2026-12-13

Синхронизация снимка OpenAPI Seller API от 13 декабря 2026. Обновление Ozon от 9 декабря новых изменений спецификации не содержит.

Пути: 500 → 500 (+0 / −0). Схемы: 2395 → 2395 (+0 / −0).
Рантайм клиента не менялся (`http-methods` без изменений).

### Changed

- В описаниях поправлены опечатки, орфография и латинские символы, совпадающие по начертанию с кириллицей. Типы, имена полей и флаги required не менялись.
- В примерах JSON латинские идентификаторы записаны латиницей.
  - `/v1/actions/candidates` и `/v1/actions/products`: значение `last_id` — `bnVcbA`;
  - `/v3/chat/history`: `user.type` — `Customer`;
  - `/v1/actions/auto-add/products/list` и `/v1/actions/auto-add/products/candidates`: ключ `product_id`.

### Notes

- Пункты обновления от 9 декабря про `/v1/delivery/check` уже вошли в 0.27.1. В этом снимке метод не менялся. Ссылка на `swagger.json`, запись вебинара про «Сервисы для бизнеса» и переход на OAuth 2.0, а также база знаний витрины в снимок спецификации не входят.
- В `description` пакета добавлено покрытие API, в `keywords` — «озон». Скрипт синхронизации берёт remote из upstream `main`. Для ветки `chore` добавлен `renovate.json`.

## [0.27.1] - 2026-12-10

Синхронизация снимка OpenAPI Seller API с обновлениями Ozon от 7, 8 и 9 декабря 2026.

Пути: 500 → 500 (+0 / −0). Схемы: 2395 → 2395 (+0 / −0).
Рантайм клиента не менялся (`http-methods` без изменений).

### Changed

- У `/v1/product/action/timer/update` название «Обновление таймера актуальности минимальной цены» заменено на «Обновить таймер актуальности ограничений для акций и стратегий». Описание про срок 30 дней и продление через повторный вызов с `product_ids` сохранено. Запрос и ответ не менялись.
- В примерах `/v1/product/action/timer/update` значение `product_ids` записано массивом строк. Тип поля остаётся `string[]`. Раньше в примере тела запроса стояло число, а в примере поля — число без кавычек.
- У `/v1/delivery/check` сняты пометка deprecated и предупреждение «Метод устаревает и будет отключён». Название «Проверить доступность доставки для покупателя» заменено на «Проверить необходимость указания электронной почты покупателя». Описание: метод проверяет, нужно ли указывать электронную почту покупателя, чтобы создать заказ. Текст про доступность доставки Ozon и про то, что метод не учитывает ограничения по сумме покупки, категории товаров и географии, удалён. Запрос не менялся.
- В описании `is_possible` ответа `/v1/delivery/check` смысл значения сменился. `true` — электронную почту указывать не нужно. `false` — укажите электронную почту покупателя в запросе `/v2/order/create`, параметр `buyer.email`. Тип поля остаётся необязательный `boolean`. Прежняя формулировка: «`true`, если доставка доступна».
- В описании `filter.visual_status_name` запроса `/v1/returns/list` добавлены значения. Тип поля остаётся `string`.
  - `DisputeClosed` — закрыт спор с покупателем;
  - `NotAccepted` — возврат не приняли в пункте выдачи;
  - `PotentiallyLost` — поиск товара;
  - `WriteOff` — товар списан;
  - `CheckAtPickupPoint` — поиск товара в пункте выдачи.
- Уточнены формулировки уже перечисленных значений `filter.visual_status_name`: `PartialCompensationReturned` — «вернули часть денег покупателю» (было «вернули часть денег»); `CompensationOffered` — «ожидает вашего решения о компенсации» (было «ожидает вашего решения по компенсации»).
- В описании `returns.visual.status.sys_name` ответа `/v1/returns/list` перечислен тот же набор статусов, что у `filter.visual_status_name`, включая пять новых значений и две уточнённые формулировки. Тип поля остаётся `string`. Раньше описание было «Системное название статуса возврата» без перечня.

### Notes

- Ссылка на `swagger.json` в разделе документации Ozon Seller API в снимок спецификации не входит.
- В обновлении от 7 декабря названо только новое название `/v1/product/action/timer/update`. Правка примеров `product_ids` там не указана.
- В обновлении от 8 декабря названы пять новых значений `filter.visual_status_name` и обновление описания `returns.visual.status.sys_name`. Уточнение формулировок `PartialCompensationReturned` и `CompensationOffered` там не указано.

## [0.27.0] - 2026-12-05

Синхронизация снимка OpenAPI Seller API с обновлениями Ozon от 3 и 4 декабря 2026.

Пути: 500 → 500 (+0 / −0). Схемы: 2395 → 2395 (+0 / −0).
Рантайм клиента не менялся (`http-methods` без изменений).

### Changed

- `/v1/finance/cash-flow-statement/list` помечен deprecated. Замена — `/v1/finance/balance`. Запрос и ответ не менялись. Текст про периоды с 01 по 15 и с 16 по 31 и раздел «Финансы → Баланс → Доходы и расходы» сохранены.
- `/v1/finance/balance` перенесён из бета-раздела в основной. Из описания убрана ссылка на обсуждение метода. Запрос и ответ не менялись.
- В описании `postings.status` ответа `/v1/posting/fbp/list` перечислены значения. Тип поля остаётся `string`: `acceptance_in_progress`, `arbitration`, `awaiting_approve`, `awaiting_deliver`, `awaiting_packaging`, `awaiting_registration`, `cancelled`, `client_arbitration`, `delivered`, `delivering`, `driver_pickup`, `not_accepted`.
- В описании `posting.substatus` ответа `/v1/posting/fbp/get` перечислены значения. Тип поля остаётся `string`.

### Breaking

- В запросе `/v2/delivery/checkout` обязателен `items`. В элементе `items` обязателен `quantity`. `offer_id` и `sku` в сгенерированном типе остаются необязательными. Если передан `delivery_type.courier`, обязательны `coordinates`, `coordinates.latitude` и `coordinates.longitude`. `delivery_type`, `courier` и `pick_up` остаются необязательными.
- `posting.status` ответа `/v1/posting/fbp/get` сменил тип с `integer` (`int64`) на `string`. Поле остаётся необязательным. В описании те же значения, что у `postings.status` ответа `/v1/posting/fbp/list`.

### Notes

- Документация на сайте и Swagger расходятся. Для `/v2/delivery/checkout` сайт требует и `items.offer_id`, и `items.sku`; в Swagger это `oneOf` — один из двух, плюс обязательный `quantity`. Для `/v1/posting/fbp/get` сайт описывает только тексты `status` и `substatus`; в Swagger `status` ещё и сменил тип.
- Типы оставлены как сгенерированы из Swagger, без ручных правок. Формулировки изменений взяты из описаний в Telegram. Пункты от 3 декабря про `/v2/analytics/stock_on_warehouses` и `/v2/posting/fbs/package-label` уже вошли в 0.26.0.

## [0.26.0] - 2026-12-03

Синхронизация снимка OpenAPI Seller API с обновлениями Ozon от 1 и 3 декабря 2026.

Пути: 497 → 500 (+3 / −0). Схемы: 2373 → 2395 (+22 / −0).
Рантайм клиента не менялся (`http-methods` без изменений).

### Added

- Бета-методы маркировки. В описаниях — ссылка на обсуждение в сообществе разработчиков. `gtin/add` и `gtin/delete` — только для продавцов из России и СНГ; у `gtin/add` есть ссылка на описание GTIN в Базе знаний.
  - `POST /v1/product/marking/info/list` — информация о маркировке. Запрос: необязательные `cursor`, `skus` (`string[]`), `filter`; обязательный `limit` (`int32`, по умолчанию 100). В `filter`: `block_status` (`ON_MARKET` — прошёл проверку, `HIDE_SOON` — скоро скроем, `HIDDEN` — скрыт), `marking_filter` (`IS_MARKING` — код маркировки нужен и его нельзя изменить, `IS_MARKING_CAN_EDIT` — нужен и можно изменить, `NOT_MARKING_CAN_EDIT` — не нужен и можно изменить, `NOT_MARKING` — не нужен), `tracking_systems` (`MERCURY` — «Меркурий», `RNPT` — регистрационный номер партии товара). Ответ: `cursor`, `response`. Поля элемента `response` необязательные: `sku` (`int64`), `blocked_status` (`UNSPECIFIED`, `ALL`, `ON_MARKET`, `HIDE_SOON`, `HIDDEN`), `cis_count` (`int32`), `gtins` (`gtin`, `marking_code_type`, `recommendation`: `UNSPECIFIED` / `GTIN_NOT_REGISTERED` / `MULTIPLE_REGISTERED_GTINS`, `validation_status`: `UNSPECIFIED` / `VALID` / `INVALID` / `IN_PROGRESS`), `is_editable`, `is_item_expiring`, `is_marking`, `is_mercury`, `is_rnpt`, `marking_code_type` (`UNSPECIFIED`, `INDIVIDUAL`, `SET`, `COMPLEX`, `GROUP`), `marking_data_type` (`UNSPECIFIED`, `EXEMPLAR`, `OSU_OR_EXEMPLAR`, `NONE_OSU_OR_EXEMPLAR`), `okpd2`, `restriction_date`, `tnved`, `validation_statuses` (`UNSPECIFIED`, `INN_NOT_REGISTERED`, `GTIN_NOT_REGISTERED`, `TNVED_IS_EMPTY`, `MULTIPLE_REGISTERED_GTINS`, `INN_PENDING`, `GTIN_PENDING`).
  - `POST /v1/product/marking/gtin/add` — добавить GTIN. Запрос: обязательный `sku_gtin_pairs` (`sku` `int64`, `gtin`). К одному SKU можно привязать до пяти GTIN. Ответ: `sku_gtin_pairs`.
  - `POST /v1/product/marking/gtin/delete` — удалить GTIN. Запрос: обязательный `sku_gtin_pairs` (`sku` `int64`, `gtin`). Ответ: `sku_gtin_pairs`.

### Changed

- `/v2/analytics/stock_on_warehouses` помечен deprecated, отключение 28 декабря 2026 года. Замена — `/v1/analytics/stocks`. Раньше предупреждение говорило «в будущем», без даты. Запрос и ответ не менялись.
- У `/v2/posting/fbs/package-label` снята пометка deprecated и удалена фраза об отключении 2 ноября 2026 года с переходом на `/v3/posting/fbs/package-label/create` и `/v2/posting/fbs/package-label/get`. Предупреждение про новые этикетки FBS с 5 октября 2026 года и текст про rFBS сохранены. Запрос и ответ не менялись.

### Notes

- Схемы заявки на поставку, грузомест и транспортных грузомест из раздела «Порядок работы с методами → Управляйте заказами FBO, FBS и rFBS → Схема FBO» в снимок спецификации не попали. Пути и схемы поставок не менялись.
- Пометка deprecated и дата отключения 2 ноября 2026 года сняты только у `/v2/posting/fbs/package-label`. У `/v1/posting/fbs/package-label/create`, `/v2/posting/fbs/package-label/create` и `/v1/posting/fbs/package-label/get` они сохранены.

## [0.25.1] - 2026-11-26

Синхронизация снимка OpenAPI Seller API с обновлениями Ozon от 25 ноября 2026.

Пути: 497 → 497 (+0 / −0). Схемы: 2373 → 2373 (+0 / −0).
Рантайм клиента не менялся (`http-methods` без изменений).

### Changed

- В описаниях `/v1/finance/accrual/postings` и `/v1/finance/accrual/by-day` добавлено: полный список начислений получается совместным использованием этих методов. Запросы и ответы не менялись. Прежние тексты сохранены: ссылка на обсуждение в сообществе разработчиков; у `/v1/finance/accrual/by-day` — передача `date` из предыдущего запроса вместе с `last_id` (иначе `400 Bad Request`) и предупреждение, что состав ответа за недавнюю дату может меняться.

### Notes

- Описания ошибок из раздела «Частые ошибки» в снимок спецификации не попали.
  - `CARGO_OVH_EXCEEDED` и `POSTING_IS_ALREADY_IN_ANOTHER_CONTAINER` — для `/v1/carriage/container/fill`;
  - `no access to this method` — для `/v1/product/prices/details`.
- Пункт обновления от 24 ноября 2026 про устаревание `/v1/posting/cutoff/set` уже описан в 0.25.0. В этом снимке метод не менялся.

## [0.25.0] - 2026-11-24

Синхронизация снимка OpenAPI Seller API с обновлениями Ozon от 23 и 24 ноября 2026.

Пути: 497 → 497 (+0 / −0). Схемы: 2373 → 2373 (+0 / −0).
Рантайм клиента не менялся (`http-methods` без изменений).

### Added

- Необязательные `is_extra_packed` и `is_sealed` (`boolean`) в ответах отправлений FBO.
  - `postings.is_extra_packed` и `postings.is_sealed` в ответе `/v3/posting/fbo/list`;
  - `result.is_extra_packed` и `result.is_sealed` в ответе `/v2/posting/fbo/get`.
  `is_extra_packed` — в отправлении есть товары, которые нужно доупаковать при отгрузке. `is_sealed` — есть товары, которые нужно опломбировать при отгрузке.

### Changed

- `/v1/posting/cutoff/set` помечен deprecated, отключение 20 декабря 2026 года. Запрос и ответ не менялись. Предупреждение про статус «Уточнение сроков доставки» и текст про продавца или неинтегрированного перевозчика сохранены.
- Срок отключения устаревших счётчиков перенесён с 23 ноября 2026 года на 7 декабря 2026 года. Поля не удалены.
  - `result.total` в ответе `/v3/product/list` — замена `result.total_items`;
  - `total` в ответах `/v4/product/info/stocks` и `/v5/product/info/prices` — замена `total_items`.

## [0.24.1] - 2026-11-20

Синхронизация снимка OpenAPI Seller API с обновлениями Ozon от 20 ноября 2026.

Пути: 497 → 497 (+0 / −0). Схемы: 2373 → 2373 (+0 / −0).
Рантайм клиента не менялся (`http-methods` без изменений).

### Changed

- В описании `/v1/carriage/act-discrepancy/pdf` акт о расхождениях доступен только для отгрузок с `integration_type = ozon_trip` в статусе `closed` и только для продавцов из СНГ. Запрос и ответ не менялись.
- В описании `/v1/posting/cutoff/set` добавлено предупреждение: метод только для отправлений в статусе «Уточнение сроков доставки». Разметка `<aside class="warning">` попала в комментарий как есть. Текст про продавца или неинтегрированного перевозчика сохранён. Запрос и ответ не менялись.
- В описании `status` ответа `/v1/carriage/get` обновлён перечень статусов перевозки. Тип поля остаётся `string`.
  - ожидает подтверждения: `new`, `awaiting_retry`, `in_process`, `success`, `pending`;
  - в перевозке найдены ошибки: `error`;
  - сформирована: `received`, `formed`, `sended`, `completion_enqueued`, `completion_processing`, `completion_failed`;
  - завершена: `completed`;
  - отменена: `cancelation_enqueued`, `cancelation_processing`, `cancelation_failed`.
  Из описания ушли `closed` («завершена после приёмки») и `cancelled` («отменена»). `received` и `sended` отнесены к группе «сформирована».
- В описании `/v1/finance/accrual/by-day`: если запрашивать начисления за недавнюю дату, состав ответа может меняться из-за появления новых начислений. Запрос и ответ не менялись.
- В описании `last_id` ответа `/v1/finance/accrual/by-day`: если параметр пустой, начислений больше нет. Срок жизни идентификатора — 15 минут — сохранён. Тип поля не менялся.

### Notes

- Описание `/v1/carriage/act-discrepancy/pdf` по-прежнему указывает статус отгрузки `closed`, тогда как описание `status` ответа `/v1/carriage/get` больше не содержит `closed` и `cancelled`.

## [0.24.0] - 2026-11-17

Синхронизация снимка OpenAPI Seller API с обновлениями Ozon от 17 ноября 2026.

Пути: 486 → 497 (+11 / −0). Схемы: 2328 → 2373 (+45 / −0).
Рантайм клиента не менялся (`http-methods` без изменений).

### Added

- Бета-методы «Сбор первых отзывов». В описаниях — ссылка на обсуждение в сообществе разработчиков.
  - `POST /v1/review/first-reviews-collection/planned-product/activate` — запустить запланированный сбор. Запрос: `skus`. Ответ: `status` (`SUCCESS`, `FAILED`), `sku_validation_error.skus`.
  - `POST /v1/review/first-reviews-collection/product/add` — добавить товары. Запрос: `skus`, `target` (`int32`). Ответ: `status`, `sku_validation_error` (`reason`, `skus`).
  - `POST /v1/review/first-reviews-collection/product/delete` — удалить товары. Запрос: `skus`. Ответ: `status`, `sku_validation_error.skus`.
  - `POST /v1/review/first-reviews-collection/product/repeat` — повторить сбор. Запрос: `skus`. Ответ: `status`, `sku_validation_error.skus`.
  - `POST /v1/review/first-reviews-collection/product/toggle` — остановить или продолжить. Запрос: `skus`, `toggle` (`ON`, `OFF`). Ответ: `status`, `sku_validation_error.skus`.
  - `POST /v1/review/first-reviews-collection/product/update-target` — изменить цель. Запрос: `skus`, `target` (`int32`). Ответ: `status`, `sku_validation_error.skus`.
  - `POST /v1/review/first-reviews-collection/product/list` — товары в сборе. Запрос: `limit`, `offset`. Ответ: `has_next`, `has_excluded_categories`, `is_only_excluded_categories`, `items` (`sku`, `in_promotion`, `activation_at`).
  - `POST /v1/review/first-reviews-collection/product/list-detailed` — подробный список. Запрос: `last_id`, `limit`, `status` (`ACTIVE`, `ALL`, `COLLECTED`, `PLANNED`, `STOPPED`). Ответ: `has_next`, `last_id`, `items` (`sku`, `status` `ACTIVE`/`COLLECTED`/`PLANNED`/`STOPPED`, `target`, `activated_count`, `activation_at`, `is_available`, `actions`: `CONTINUE_COLLECTING`, `DELETE_ITEM`, `REPEAT_COLLECTING`, `STOP_COLLECTING`, `UPDATE_TARGET`).
- Бета-методы отчётов о реализации. В описаниях — ссылка на обсуждение в сообществе разработчиков.
  - `POST /v1/report/finance/realization/list` — номера отчётов. Запрос: `from`, `to`. Ответ: `reports` (`number`, `from`, `to`). Отчёты доступны с настоящего времени по сентябрь 2023 года включительно.
  - `POST /v1/report/finance/realization/number/create` — идентификатор отчёта по номеру. Запрос: `number`. Ответ: `code`.
  - `POST /v1/report/finance/realization/number/posting/create` — идентификатор позаказного отчёта по номеру. Запрос: `number`. Ответ: `code`.
- В запрос `/v5/product/info/prices` добавлен необязательный `filter.price_index_country` (`RU`, `KZ`).
- В `items.price_indexes` ответа `/v5/product/info/prices` добавлен необязательный `competitor_index_data` (`min_price`, `min_price_currency`, `min_price_in_seller`, `min_price_in_seller_currency`, `price_index_color`, `price_index_value`). В `external_index_data`, `ozon_index_data` и `self_marketplaces_index_data` добавлены необязательные `min_price_in_seller`, `min_price_in_seller_currency` и `price_index_color` (`WITHOUT_INDEX`, `GREEN`, `YELLOW`, `RED`, `SUPER`).
- В описания типов отчёта добавлены `FINANCE_REALIZATION_NUMBER` и `FINANCE_REALIZATION_NUMBER_POSTING`. Тип полей остаётся `string`:
  - `result.report_type` в ответе `/v1/report/info`;
  - `report_type` в запросе `/v1/report/list` и `result.reports.report_type` в ответе.
- Пломбы в отправлениях FBS. Новые поля необязательные. `available_actions` и `mark_type` остаются `string` / `string[]` / `unknown`, в описания добавлены значения.
  - В `postings.available_actions` ответов `/v4/posting/fbs/list` и `/v4/posting/fbs/unfulfilled/list` и в `result.available_actions` ответа `/v3/posting/fbs/get`: `edit_seal_number`, `set_seal_number`.
  - `postings.products.sealing_allowed` в ответах `/v4/posting/fbs/list` и `/v4/posting/fbs/unfulfilled/list`; `result.products.sealing_allowed` в ответе `/v3/posting/fbs/get`.
  - `result.product_exemplars.products.exemplars.seal_number` в ответе `/v3/posting/fbs/get`.
  - `result.products.exemplars` (`exemplar_id`, `seal_number`) в ответе `/v2/posting/fbs/get-by-barcode`.
  - `products.sealing_allowed` в ответах `/v6/fbs/posting/product/exemplar/create-or-get` и `/v5/fbs/posting/product/exemplar/status`.
  - Значение `seal_number` у `products.exemplars.marks.mark_type`: в ответах create-or-get и status, в запросе `/v6/fbs/posting/product/exemplar/set`, в запросе и ответе `/v5/fbs/posting/product/exemplar/validate`.

### Changed

- Помечены deprecated, отключение 17 января 2027 года. Пути, запросы и ответы не менялись.
  - `/v1/report/realization/posting/create` → `/v1/report/finance/realization/list` и `/v1/report/finance/realization/number/posting/create`.
  - `/v2/finance/realization` → `/v1/report/finance/realization/list`, `/v1/report/finance/realization/number/create` и `/v1/report/info`.
  - `/v1/finance/realization/posting` → `/v1/report/finance/realization/list`, `/v1/report/finance/realization/number/posting/create` и `/v1/report/info`.
- В описании `barcode` запроса `/v2/posting/fbs/get-by-barcode`: штрихкод отправления или номер пломбы товара. Тип поля не менялся.
- В описаниях лимиты запросов. Контракты не менялись.
  - `/v3/supply-order/list` и `/v3/supply-order/get` — не больше 1800 запросов в час.
  - `/v1/supply-order/timeslot/update` — не больше 300 запросов в час.
- В описании `/v2/products/stocks` к проверке зарезервированных товаров добавлен `/v1/product/info/warehouse/stocks` рядом с `/v2/product/info/stocks-by-warehouse/fbs`.
- `/v1/delivery/check` помечен deprecated: «метод устаревает и будет отключён». Даты и замены в снимке нет. В обновлении Ozon от 17 ноября этого метода нет.

### Breaking

- `discount_type` в запросах `/v1/seller-actions/create/discount-with-condition`, `/v1/seller-actions/create/multi-level-discount` и `/v1/seller-actions/create/voucher` больше не принимает `CURRENCY`. Остался `PERCENT`.
- `buyer.email` в запросе `/v2/order/create` обязателен. В обновлении Ozon от 17 ноября смена обязательности не указана.

### Notes

- В обновлении Ozon для `/v2/order/create` описаны ошибки `DELIVERY_WAREHOUSE_NOT_FOUND`, `DELIVERY_NO_ROUTE`, `DELIVERY_SLOT_NOT_FOUND`, `DELIVERY_METHOD_NOT_FOUND`, `INVALID_ITEM` и `USER_DELIVERY_UNAVAILABLE`. В снимок спецификации они не попали.
- Из описания `/v1/delivery/point/list` убран ошибочный блок `@default` со схемой ошибки. Запрос и ответ не менялись. В обновлении Ozon от 17 ноября этого метода нет.

## [0.23.0] - 2026-11-13

Синхронизация снимка OpenAPI Seller API с обновлениями Ozon от 12 ноября 2026.

Пути: 484 → 486 (+2 / −0). Схемы: 2320 → 2328 (+8 / −0).
Рантайм клиента не менялся (`http-methods` без изменений).

### Added

- `POST /v2/product/certificate/products/list` — список товаров, привязанных
  к сертификату. Запрос: `certificate_id` (`int32`), `limit` (`int64`),
  необязательные `last_id` (`int64`, пагинация по `products.sku`) и
  `filter.status` (`awaiting_verification`, `approved`, `declined`,
  `background_check`). Ответ: `products` (`image`, `name`, `offer_id`, `sku`,
  `status`), `total`.
- `POST /v1/product/mismatches/list` — несоответствия характеристик товаров.
  Запрос: `skus`. Ответ: `result` (`sku`, `has_mismatches`, `mismatches`:
  `id`, `mismatch_text`, `attribute_ids`). В обновлении Ozon от 12 ноября
  этого метода нет.

### Changed

- `/v1/product/certificate/products/list` помечен deprecated, отключение
  12 декабря 2026. Замена — `/v2/product/certificate/products/list`. Путь,
  запрос и ответ v1 не менялись.

## [0.22.0] - 2026-11-11

Синхронизация снимка OpenAPI Seller API с обновлениями Ozon от 11 ноября 2026.

Пути: 484 → 484 (+0 / −0). Схемы: 2319 → 2320 (+1 / −0).
Рантайм клиента не менялся (`http-methods` без изменений).

### Added

- В элемент `products` ответа `/v2/actions/products` добавлен необязательный
  `action_price_before_auto_add` (`amount`, `currency`): предельная цена
  товара до автодобавления в акцию.

## [0.21.0] - 2026-11-10

Синхронизация снимка OpenAPI Seller API с обновлениями Ozon от 10 ноября 2026.

Пути: 484 → 484 (+0 / −0). Схемы: 2319 → 2319 (+0 / −0).
Рантайм клиента не менялся (`http-methods` без изменений).

### Added

- В ответ `/v1/finance/accrual/by-day` добавлен необязательный `quantity`
  (`int32`, количество товара):
  - `accruals.item_fees.fees.quantity` — у элемента начисления по товару;
  - `accruals.posting.products.quantity` — у товара в отправлении.
    В обновлении Ozon поле названо `accruals.posting_products.quantity`.

### Changed

- Перенос методов из бета-раздела в основной отражён только в описаниях:
  убраны ссылки на обсуждения в сообществе разработчиков. У методов
  транспортных грузомест также убрана ссылка «Подробнее о работе с
  транспортными грузоместами». Пути, запросы и ответы не менялись.
  - `/v2/cargoes/get`, `/v2/cargoes/delete`, `/v2/cargoes/delete/status`,
    `/v1/cargoes/transport/activate`, `/v1/cargoes/transport/activate/status`,
    `/v1/cargoes/transport/create`, `/v1/cargoes/transport/create/status`,
    `/v1/cargoes/transport/bind`, `/v1/cargoes/transport/bind/status`,
    `/v1/cargoes/supplies/get`,
    `/v1/cargoes/label/transport-by-order/create`,
    `/v1/cargoes/label/transport-by-order/status`,
    `/v1/cargoes/label/transport/create`,
    `/v1/cargoes/label/transport/status`;
  - `/v1/notification/set`, `/v1/notification/update`,
    `/v1/notification/delete`, `/v1/notification/check`,
    `/v1/notification/enable`, `/v1/notification/list`,
    `/v1/notification/push-type/list`;
  - `/v1/supply-order/act/summary/get`, `/v1/supply-order/act/product/get`,
    `/v1/supply-order/act/accept`, `/v1/supply-order/act/accept/status`;
  - `/v1/report/realization/posting/create` — текст отчёта сохранён.
- У `/v1/product/info/stocks-by-warehouse/fbo` в заголовке и в описании
  ответа 200 «стоках» заменено на «остатках». Ссылка на обсуждение убрана.
- У `/v1/supply-order/cancel` и `/v1/supply-order/cancel/status` убрано
  пустое описание (`description: null`). В обновлении Ozon этих методов нет.

## [0.20.0] - 2026-11-06

Синхронизация снимка OpenAPI Seller API с обновлениями Ozon от 5 и 6 ноября
2026.

Пути: 482 → 484 (+2 / −0). Схемы: 2307 → 2319 (+12 / −0).
Рантайм клиента не менялся (`http-methods` без изменений).

### Added

- `POST /v1/order/code/get` — код выдачи заказа для покупателя. Запрос:
  `order_number`. Ответ: `code`, `valid_until`. Код используется, чтобы
  сформировать QR.
- `POST /v1/return/box/get-by-barcode` — информация о возвратной коробке по
  штрихкоду с этикетки (бета). Запрос: `barcode` (`lozon_id`). Ответ:
  `box_id`, `box_barcode`, `label_barcode`, `cargo_box_id`, `supply_id`,
  `state`, `type`, `return_type`, `warehouse`, `destination_warehouse`,
  `dimensions`, `weight`, `volume_in_litres`, `utilization_reason`,
  `updated_at`.
- В `buyer` запроса `/v2/order/create` добавлен необязательный `email`.

## [0.19.2] - 2026-11-03

Синхронизация снимка OpenAPI Seller API с обновлениями Ozon от 22 и 28 октября
и 2 ноября 2026.

### Changed

- В примерах ответов хост `ir-3.ozone.ru` заменён на `ir.ozone.ru`:
  `picture` у `/v1/description-category/attribute/values`, `primary_image` и
  `images` у `/v4/product/info/attributes`, `file_url` у
  `/v1/posting/fbs/package-label/get`, `file` у `/v1/report/info` и
  `/v1/report/list`.

## [0.19.1] - 2026-10-24

Синхронизация снимка OpenAPI Seller API с обновлениями Ozon от 22 октября 2026.

### Changed

- В описаниях `prices.price` (`/v1/product/import/prices`) и
  `products.action_price` (`/v1/actions/products/update`) указано, что
  предельная цена, изменённая любым из этих методов, обновляется в карточке
  товара.
- `npm audit fix` (devDependencies).

## [0.19.0] - 2026-10-22

Синхронизация снимка OpenAPI Seller API с обновлениями Ozon от 16 и 22 октября
2026.

### Added

- В элемент `articles` ответа `/v1/return/giveout/info` добавлены `barcodes`
  (`type`: `BT_DATA_MATRIX`, `BT_SCAN_IT`, `BT_LOZON_ID`, `BT_BARCODE`;
  `value`) и `type` (`UNSPECIFIED`, `EXEMPLAR`, `POSTING`, `TRANSIT_BOX`).

### Changed

- В `/v2/actions/products/deactivate` порог `action_price` для акций
  «Эластичный бустинг» и «Максимальный бустинг» — больше или равна лимиту
  акции.
- В `action_price` запросов `/v1/seller-actions/products/add`,
  `/v1/actions/auto-add/products/update` и
  `/v2/actions/auto-add/products/update` нецелое число округляется вверх.
- В описании `/v1/analytics/data` раздел кабинета переименован в
  «Аналитика → Продажи моих товаров».
- Пример `GET /v1/cargoes-label/file/{file_guid}` убран из README и
  комментариев `requestRaw()`.

### Removed

- `GET /v1/cargoes-label/file/{file_guid}`. Путей с шаблоном в типах больше нет.

### Breaking

- Путь больше не описан спецификацией. Замена — `POST /v1/cargoes-label/get`:
  передать `operation_id` из `/v1/cargoes-label/create` и при `status: SUCCESS`
  взять `result.file_url`. Поле `result.file_guid` deprecated.

## [0.18.0] - 2026-10-16

Синхронизация снимка OpenAPI Seller API с обновлениями Ozon от 15 октября 2026.

### Added

- В ответ `/v1/returns/list` добавлен `courier_delivery`: `failed_attempts`,
  `total_attempts`.
- В ответ `/v1/warehouse/fbs/return-mile/check` добавлены
  `is_courier_return_mile_available` и `is_dropoff_return_mile_available`.
- В запросы `/v1/warehouse/fbs/create` и `/v1/warehouse/fbs/first-mile/update`
  добавлен необязательный `courier_return_warehouse_info`: `comment`,
  `courier_return_warehouse_id`, `is_courier_return_warehouse_match`.

### Changed

- Помечены deprecated, отключение 2 ноября 2026. В предупреждении про новые
  этикетки FBS с 5 октября формулировка «будет возвращать» заменена на
  «возвращает».
  - `/v2/posting/fbs/package-label` → `/v3/posting/fbs/package-label/create` и
    `/v2/posting/fbs/package-label/get`.
  - `/v1/posting/fbs/package-label/create` и
    `/v2/posting/fbs/package-label/create` →
    `/v3/posting/fbs/package-label/create`.
  - `/v1/posting/fbs/package-label/get` → `/v2/posting/fbs/package-label/get`.

## [0.17.0] - 2026-10-13

Синхронизация снимка OpenAPI Seller API с обновлениями Ozon от 13 октября 2026.

### Added

- В элемент `result` ответа `/v2/posting/fbs/act/get-postings` добавлены
  `is_blr_traceable` и `scanit`.

## [0.16.0] - 2026-10-12

Синхронизация снимка OpenAPI Seller API с обновлениями Ozon от 9 октября 2026.

### Added

- `POST /v1/supply-order/shipment-plan-compliance/get` — выполнение плана
  отгрузок (бета). Ответ: `compliance_rate_percent`, `interval_days`,
  `min_compliance_percent`, `rate_details`, `restrictions` (статусы
  `DISABLED` / `ENABLED`).
- В ответы `/v2/product/certification/options` и
  `/v2/product/certification/params` добавлено `variants` (`name`, `value`).
  Для `CERTIFICATE_COUNTRY` значение `NotEAEU` разрешает любой код страны в
  `params.certificate_country`.
- В ответ `/v2/product/certificate/create` добавлено `number_mask` при
  `params.name = NUMBER`.

### Changed

- `/v2/product/certification/options`, `/v2/product/certification/params` и
  `/v2/product/certificate/create` выведены из беты.
- В запросах `/v2/product/certification/params` и
  `/v2/product/certificate/create`: суммарный размер `params.files` до 10 МБ;
  `params.certificate_country` — код страны в верхнем регистре;
  `params.expired_date.date` не раньше `params.issue_date` и не передаётся при
  `infinite`.

### Breaking

- `params.accordance_type` в `/v2/product/certification/params` и
  `/v2/product/certificate/create` больше не принимает
  `TECHNICAL_REGULATIONS_RF`, `TECHNICAL_REGULATIONS_CU` и `GOST`. Остались
  `UNKNOWN`, `EAEU`, `NATIONAL`, `CHEMICAL_PRODUCTS`, `SAFETY_DATA_SHEET`,
  `REJECTION_LETTER`.

## [0.15.0] - 2026-10-06

Синхронизация снимка OpenAPI Seller API с обновлениями Ozon от 5–6 октября 2026.

### Added

- `POST /v1/barcode/delete` — отвязать штрихкод от товара. Запрос: пары
  `barcode` и `sku`. Пустой `errors` — все штрихкоды отвязаны. Нельзя отвязать
  при остатках или если с их продажи прошло меньше 6 месяцев.

### Changed

- Создавать отгрузку `/v1/carriage/create` можно, если в ответе
  `/v2/carriage/delivery/list` у `methods.carriages.available_actions` есть
  `create`. Значения: `create`, `get_details`, `get_assembly_list`.
- В запрос `/v2/product/certification/params` добавлен пример тела.
- `npm audit fix` (devDependencies).

## [0.14.0] - 2026-09-28

Синхронизация снимка OpenAPI Seller API с обновлениями Ozon от 28 сентября 2026.

### Added

- `declared_price`: строка в запросе `/v1/product/import/prices`; `amount` и
  `currency` в ответах `/v5/product/info/prices` и `/v3/product/info/list`.

## [0.13.0] - 2026-09-25

Синхронизация снимка OpenAPI Seller API с обновлениями Ozon от 24–25 сентября
2026.

### Added

- `POST /v1/warehouse/rfbs/return-point/list` — пункты возврата склада rFBS
  (бета).
- `SHOWCASE_SELECT_ACTIVE` в `filter.visibility` запросов `/v3/product/list` и
  `/v4/product/info/attributes`.
- `total_items` в ответах `/v3/product/list`, `/v4/product/info/stocks` и
  `/v5/product/info/prices`.
- `return_point` в ответе `/v1/delivery-method/return/settings/get`.
- `return_point_id` в запросах `/v1/warehouse/erfbs/aggregator/create` и
  `/v1/warehouse/erfbs/aggregator/delivery-method/update`.

### Changed

- `total` в ответах `/v3/product/list`, `/v4/product/info/stocks` и
  `/v5/product/info/prices` помечен deprecated (отключение 23 ноября 2026).
- `/v3/posting/fbs/package-label/create` и
  `/v2/posting/fbs/package-label/get` выведены из беты.
- В описаниях `/v2/posting/fbs/package-label`,
  `/v1/posting/fbs/package-label/create`,
  `/v2/posting/fbs/package-label/create` и
  `/v1/posting/fbs/package-label/get`: с 5 октября 2026 методы возвращают новые
  этикетки FBS.
- `npm audit fix` (devDependencies).

## [0.12.0] - 2026-09-22

Синхронизация снимка OpenAPI Seller API с обновлениями Ozon от 22 сентября 2026.

### Added

- `POST /v1/actions/products/update`.
- `POST /v2/actions/candidates`, `/v2/actions/products`,
  `/v2/actions/products/deactivate`.
- `POST /v2/actions/auto-add/products/list`, `.../candidates`, `.../delete`,
  `.../update`.
- `POST /v3/posting/fbs/package-label/create` и
  `POST /v2/posting/fbs/package-label/get`.
- `scanit` в ответах `/v4/posting/fbs/list`,
  `/v4/posting/fbs/unfulfilled/list` и `/v3/posting/fbs/get`.

### Changed

- Помечены deprecated (отключение 13 октября 2026): `/v1/actions/candidates`,
  `/v1/actions/products`, `/v1/actions/products/activate`,
  `/v1/actions/products/deactivate` и четыре метода
  `/v1/actions/auto-add/products/*` (`list`, `candidates`, `delete`, `update`).
- В описаниях `/v2/posting/fbs/package-label`, `/v1` и `/v2`
  `package-label/create`, `/v1/posting/fbs/package-label/get` указано
  отключение 2 ноября 2026. Флаг `@deprecated` не выставлен.
- В `/v2/posting/fbs/get-by-barcode` штрихкод для `barcode` берётся из
  `barcodes` или `scanit`.

## [0.11.0] - 2026-09-18

Синхронизация снимка OpenAPI Seller API с обновлениями Ozon от 14–17 сентября
2026.

### Added

- `POST /v1/analytics/category/comparison` (бета).
- `POST /v1/analytics/local-sale/total`, `.../clusters-items/info`,
  `.../items-clusters/info` (бета).
- В ответ `/v2/draft/create/info` добавлены `limit` и `supply_id`.
- В `ErrorErrorMessageEnum` добавлены
  `LIMIT_EXCEEDED_ACCORDING_TO_SHIPMENT_DISCIPLINE` и
  `BACKUP_SUPPLY_ALREADY_USED`.
- В ответ `/v1/supply-order/content/update/status` добавлено `error_details`.
- В ответ `/v1/analytics/stocks` добавлены `inbound_replenishment`,
  `outbound_pending_delivery`, `outbound_returns_picking`,
  `outbound_returns_ready_to_ship`, `outbound_returns_return_to_seller`,
  `stock_not_being_sold`.

### Changed

- `/v1/analytics/data`: лимит 50 запросов в сутки без Premium Plus / Premium Pro.
- Обновлены описания ценовых параметров в `/v3/product/import`,
  `/v1/product/import-by-sku`, `/v3/product/info/list`,
  `/v1/product/import/prices`, `/v5/product/info/prices` и
  `/v1/product/prices/details`.
- Из описаний `integration_type_flow` у части схем отправлений убран пункт про
  `FBP`.

## [0.10.0] - 2026-09-11

Синхронизация снимка OpenAPI Seller API с обновлениями Ozon от 11 сентября 2026.

### Added

- `POST /v1/fbp/order/direct/tpl-dlv/edit` — обновление доставки сторонней
  транспортной компанией (бета).

### Changed

- В `/v1/product/import/prices` параметры `auto_action_enabled` и
  `manage_elastic_boosting_through_price` помечены deprecated.
- В `v3ImportProductsRequestItem` поле `geo_names` помечено deprecated.

## [0.9.1] - 2026-09-09

Синхронизация снимка OpenAPI Seller API с обновлениями Ozon по состоянию на
9 сентября 2026.

### Changed

- В описаниях загрузки изображений лимит 50 штук, включая `primary_image`
  (было 30).

## [0.9.0] - 2026-09-08

Синхронизация снимка OpenAPI Seller API с обновлениями Ozon от 7–8 сентября 2026.

### Added

- В ответ `/v1/product/prices/details` добавлено `prices.weight_index`.

### Changed

- В товаре запроса `/v1/seller-actions/products/add` добавлен `action_price`,
  схема стала `oneOf`.

### Removed

- `POST /v1/product/quant/info` и `POST /v1/product/quant/list`.

### Breaking

- Эти два пути больше не типизируются.
- Для `/v1/seller-actions/products/add` тело запроса нужно сверить с новой
  `oneOf`-схемой и полем `action_price`.

## [0.8.0] - 2026-09-03

Синхронизация снимка OpenAPI Seller API с обновлениями Ozon от 2–3 сентября 2026.

### Added

- `POST /v1/analytics/decommissioned-goods` — отчёт о списанных товарах (бета).
- `POST /v2/product/pictures/import`.

### Changed

- `POST /v1/product/pictures/import` deprecated, отключение 1 октября 2026.
  Замена — `/v2/product/pictures/import`.
- В `POST /v1/product/certificate/products/list` с 28 сентября 2026
  `page`/`page_size` заменяются на `last_id`/`limit`.

### Breaking

- `/v1/notification/list`: тело запроса обязательно
  (`availability_statuses`, `limit`, `offset`, `sort_dir`). Вызов без body не
  типизируется; минимум — `{}`.
- В ответе обязательны `availability_status_thresholds` и `total_count`. У
  элемента уведомления обязательны `availability_status`,
  `availability_status_date`, `disable_reason`, `problematic_type`,
  `reason_details`.

## [0.7.0] - 2026-09-01

Синхронизация снимка OpenAPI Seller API с обновлениями Ozon по состоянию на
1 сентября 2026.

### Added

- `POST /v1/description-category/dependent-attributes` — пары родительской и
  дочерней характеристик.
- `POST /v1/description-category/dependent-attributes/values` — значения
  дочерней характеристики.

### Changed

- `esbuild` закреплён на `0.27.2` (`npm audit fix`, GHSA-g7r4-m6w7-qqqr).
  Только dev toolchain.

## [0.6.1] - 2026-08-28

Синхронизация снимка OpenAPI Seller API с обновлениями Ozon по состоянию на
28 августа 2026.

### Changed

- В примерах ответов домен `ir-3.ozone.ru` заменён на `ir.ozone.ru`.

## [0.6.0] - 2026-08-21

Синхронизация снимка OpenAPI Seller API с обновлениями Ozon от 14–19 августа 2026.

### Changed

- Уточнены описания: `id` в `/v2/posting/fbs/act/get-container-labels`
  (идентификатор перевозки из `/v1/carriage/create`), метод
  `/v1/carriage/create`, `chat_type` в `/v3/chat/list`, формулировка схем в
  `/v4/product/info/stocks`.

### Breaking

- В `ChatInfoChatTypeEnum` добавлены `SELLER_PERSONAL_MANAGER_UNITY_CRM` и
  `SELLER_BUSINESS_DEVELOPMENT_GROUP`.
- `availability` в ответе `/v3/product/info/list` сужен до
  `"HIDDEN" | "AVAILABLE" | "UNAVAILABLE"`. В примерах Ozon вместо `in_stock`
  стоит `AVAILABLE`.
- `filter.delivery_schema` в запросе отчёта по отправлениям обязателен,
  например `["fbo"]` или `["fbs"]`.

## [0.5.0] - 2026-08-14

Синхронизация снимка OpenAPI Seller API с обновлениями Ozon от 13–14 августа 2026.

### Added

- `POST /v1/carriage/courier-contact/set` и
  `POST /v1/carriage/courier-contact/get`.
- Бета-методы сертификатов: `POST /v2/product/certification/options`,
  `POST /v2/product/certification/params`, `POST /v2/product/certificate/create`.
- В `/v1/analytics/stocks`: запрос — `placement_zone`, `unmarked_stocks_only`;
  ответ — `items.waiting_docs_to_export_stock_count`, `items.placement_zone`.
- В ответе `/v2/delivery/checkout` добавлено `splits.commissions`.
- В bind/unbind сертификата добавлен `skus`.
- В `/v1/product/certificate/products/list` добавлены `last_id` и `limit`; в
  ответе — `result.items.sku`.

### Changed

- `/v1/product/certificate/create` deprecated (отключение 31 августа 2026).
  Замена — v2 options / params / create.
- В bind/unbind `product_id` deprecated. Для привязки использовать `skus`.
- В списке товаров сертификата `page` и `page_size` deprecated. Для пагинации
  использовать `last_id` и `limit`.
- В enum `item_tags` метода `/v1/analytics/stocks` добавлены `MARKABLE` (запрос
  и ответ) и `UNSPECIFIED` (ответ).

### Breaking

- bind/unbind: `oneOf` (`product_id` | `skus`), `product_id` больше не required.
- Список товаров сертификата: `oneOf` (`page`+`page_size` | `limit`),
  `page` и `page_size` больше не required.
- Новые значения `item_tags` вошли в подпись типа `/v1/analytics/stocks`.

## [0.4.0] - 2026-08-11

Синхронизация снимка OpenAPI Seller API с обновлениями Ozon от 11 августа 2026.

### Added

- Бета-методы актов FBO: `POST /v1/supply-order/act/summary/get`,
  `.../product/get`, `.../accept`, `.../accept/status`.

### Changed

- В ответе `/v2/returns/rfbs/get` поле `returns.return_method_description`
  помечено deprecated.
- `npm audit fix` (devDependencies): `@redocly/openapi-core` 1.34.17 → 1.34.19,
  `js-yaml` 4.2.0 → 4.3.1, `brace-expansion` 2.1.2 → 2.1.4, `nanoid` 3.3.16 →
  3.3.18.

### Removed

- `/v2/returns/rfbs/reject`, `compensate`, `verify`, `receive-return`,
  `return-money`.

### Breaking

- Эти пути больше не типизируются. Замена — `/v1/returns/rfbs/action/set`.

## [0.3.0] - 2026-08-07

Синхронизация снимка OpenAPI Seller API с обновлениями Ozon по состоянию на
7 августа 2026.

### Breaking

- `deletion_sku_mode` обязателен в запросах создания черновиков поставок
  (crossdock, direct, multi-cluster). Значения: `PARTIAL` или `FULL`.
  Комментарий `@default PARTIAL` убран.

## [0.2.1] - 2026-08-05

Синхронизация снимка OpenAPI Seller API с обновлениями Ozon от 4 августа 2026.

### Added

- Восемь значений enum уведомлений для `/v1/notification/set`, `update`,
  `list`, `push-type/list`: `TYPE_FBO_POSTING_NEW`,
  `TYPE_FBO_POSTING_CANCELLED`, `TYPE_FBO_POSTING_STATE_CHANGED`,
  `TYPE_FBO_POSTING_DELIVERY_DATE_CHANGED`, `TYPE_FBO_STOCKS_CHANGED`,
  `TYPE_ORDER_NEW`, `TYPE_ORDER_CANCELLED`, `TYPE_ORDER_STATE_CHANGED`.

### Changed

- Уточнены описания этих enum и `is_marketplace_buyout` в ответах FBS/FBO
  list/get: выкуп товара Ozon, не только ЕАЭС.
- Уточнено описание `/v1/finance/products/buyout`.

## [0.2.0] - 2026-08-01

Синхронизация снимка OpenAPI Seller API с обновлениями Ozon за 16–30 июля 2026.

### Added

- `POST /v1/report/realization/posting/create` — позаказный отчёт о реализации
  (бета).
- `additional_data` в ответах `/v1/report/info` и `/v1/report/list`.
- В `/v1/finance/accrual/by-day` добавлены `accruals.container_fees` и значение
  `CONTAINER_FEES` в `accruals.accrued_category`.

### Changed

- Уточнены описания `date` и `last_id` в `/v1/finance/accrual/by-day`.
- Уточнено `message` ошибки 400 у `/v1/finance/realization/posting`.

## [0.1.1] - 2026-07-25

### Fixed

- Резолв типов `/limiter` при `moduleResolution: node` / `node10` через
  `typesVersions`.
- Декларации `.d.mts` больше не дублируют сгенерированный typeship.

### Changed

- В дефолты лимитера добавлены все пометодные лимиты из спецификации.
- Лицензия: GPL-3.0 → MIT.
- README на русском; добавлен `README.en.md`.

## [0.1.0] - 2026-07-25

Первый публичный релиз.

### Added

- Типизированный `OzonClient.request()` / `requestRaw()` по снимку OpenAPI
  Seller API.
- `OzonApiError`; повторы только на 429 и «Circle is open».
- Лимитер: `artefactby-ozon-seller-api/limiter`.
- Один вызов клиента — один запрос API.
