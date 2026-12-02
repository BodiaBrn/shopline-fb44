# Поіменне порівняння Surefire v1 / v2 (Спринт 5)
 
**Джерела:** [`surefire-v1/`](./surefire-v1/) (22.11.2026, 37 прогонів: 29 passed, 8 failed), [`surefire-v2/`](./surefire-v2/) (02.12.2026, Барановський Б., 37 прогонів: 33 passed, 4 failed), [`surefire-v2-original/`](./surefire-v2-original/) (30.11.2026, Шандра О.). Набір тестів однаковий: 34 методи, 37 прогонів, розбіжностей у назвах немає. Повний перелік 37 рядків — аркуш «Журнал регресії» у [`regression-log.xlsx`](./regression-log.xlsx).
 
Контрольний прогін `mvn clean test` виконав Барановський Б. 02.12.2026; завершення 23:33:29 (UTC+2), 6,323 с, 37 тестів: 33 Passed, 4 Failed, 0 Errors, 0 Skipped. Поіменна звірка всіх 37 результатів з первинним прогоном Шандри О. підтвердила повний збіг. [Нові звіти](./surefire-v2/) та [первинні звіти 30.11.2026](./surefire-v2-original/) збережено окремо ([коміт 56d925c](https://github.com/BodiaBrn/shopline-fb44/commit/56d925c4d64575da98617ad2cd135f6adf239750)). Контрольний прогін виконано після коміту порогів 30.11.2026 о 20:36 (UTC+2); це не змінює історичної хронології першого прогону.

## Тести, що змінили результат або падають на v2
 
| Тест | Вимога | v1 | v2 | Перехід | Дефект |
|---|---|---|---|---|---|
| `CartTest.addQuantityAbove99ThrowsException` | BL-10 | Failed | Passed | виправлено | BUG-MOD-005 (#17) → Closed |
| `CartTest.addSameSkuTwiceIncreasesQuantityOfExistingLine` | BL-20 | Failed | Passed | виправлено | BUG-MOD-006 (#18) → Closed |
| `DiscountCalculatorTest.volumeDiscountTenPercentExactBoundary` | BL-50 | Failed | Passed | виправлено | BUG-MOD-002 (#14) → Closed |
| `PromoCodeValidatorTest.applyUsedSingleUsePromoCodeThrowsException` | BL-80 | Failed | Passed | виправлено | BUG-MOD-004 (#16) → Closed |
| `PromoCodeValidatorTest.usedSingleUsePromoCodeWithFutureDateReturnsInvalid` | BL-70 | Failed | Passed | виправлено | BUG-MOD-004 (#16) → Closed |
| `CartTest.addItemWithBlankOrNullNameThrowsException` | BL-10 | Failed | Failed | не виправлено | BUG-MOD-007 (#19) → **Reopened** |
| `DiscountCalculatorTest.volumeDiscountRoundsHalfUp` | BL-50 | Failed | Failed | не виправлено | BUG-MOD-001 (#13) → **Reopened** |
| `PromoCodeValidatorTest.promoCodeValidOnExpirationDay` | BL-70 | Failed | Failed | не виправлено | BUG-MOD-003 (#15) → **Reopened** |
| **`DiscountCalculatorTest.shippingFeeCalculation`** | BL-60 | **Passed** | **Failed** | **регресія** | **[BUG-MOD-008 (#21)](https://github.com/BodiaBrn/shopline-fb44/issues/21) (новий)** |
 
Інші 28 прогонів: Passed → Passed (стабільно).
 
## Перевірка узгодженості
Passed v2 = Passed v1 + виправлено − регресія = 29 + 5 − 1 = **33**. Failed v2 = 8 − 5 + 1 = **4** (3 не виправлено + 1 регресія).
 
## Зміни в коді між v1 і v2 (`git diff 2bc2c08 78d7364 -- src/main`)
| Файл | Зміна | Наслідок |
|---|---|---|
| `Cart.java` | `MAX_QTY` 100 → 99; `addItem` підсумовує кількість існуючого `sku` | #17, #18 виправлено |
| `DiscountCalculator.java` | `volumeDiscount`: оператор `>` → `>=` для порогу 5000 | #14 виправлено |
| `DiscountCalculator.java` | **`shippingFee`: оператор `>=` → `>`** для порогу 1500 | **регресія [BUG-MOD-008 (#21)](https://github.com/BodiaBrn/shopline-fb44/issues/21)** |
| `PromoCodeValidator.java` | додано перевірку `singleUse && used` | #16 виправлено |
| (не змінено) | `RoundingMode.DOWN` у `volumeDiscount`; `!today.isBefore(expiresOn)`; перевірка `name` | #13, #15, #19 лишаються |
 
