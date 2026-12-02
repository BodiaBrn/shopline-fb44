# Регресійні дефекти та верифікація виправлень (Спринт 5)
 
**Команда:** Група B (ФБ-44) · **Інженер з тестування:** Барановський Б. · **Рецензент:** Мулявка Я.
**Об'єкт:** модуль `shopline-module` v2 (2.0.0) · **Первинний прогін:** 30.11.2026 · **Контрольний прогін:** 02.12.2026
**Докази:** [`surefire-v1/`](./surefire-v1/) (прогін 22.11.2026), [`surefire-v2/`](./surefire-v2/) (02.12.2026, Барановський Б.), [`surefire-v2-original/`](./surefire-v2-original/) (30.11.2026, Шандра О.), [`regression-log.xlsx`](./regression-log.xlsx)
 
---
 
## 1. Новий регресійний дефект v2
 
Тест `DiscountCalculatorTest.shippingFeeCalculation` **проходив на v1 і падає на v2**. Розробники зачепили `DiscountCalculator.shippingFee`, хоча дефект у ньому не заявлявся.
 
### [BUG-MOD-008] Регресія v2: безкоштовна доставка не діє при сумі рівно 1500.00 грн
 
**Severity:** Major
**Priority:** P2
**Linked Test:** `DiscountCalculatorTest.shippingFeeCalculation` (рядок 52; v1 — Passed, v2 — Failed)
**Linked Requirement:** BL-60
**Labels:** `module`, `regression`, `sprint:5`, `severity:major`, `priority:P2`, `status:new`
 
#### Description
У v2 змінено оператор порівняння в `DiscountCalculator.shippingFee` з `>=` на `>`. За BL-60 доставка безкоштовна, якщо сума після знижок **не менша за 1500.00 грн (включно)**. Замовлення рівно на 1500.00 грн тепер отримує платну доставку 120.00 грн. Це фінансова помилка в розрахунку для клієнта; клієнт переплачує 120.00 грн на межовій сумі, тому Major. Обхідного шляху немає, але блокування роботи модуля немає, тому P2.
У тому самому коміті v2 у `volumeDiscount` оператор `>` замінено на `>=` (виправлення BUG-MOD-002, #14); у `shippingFee` зміну зроблено в протилежний бік. Причину правки розробники не повідомили.
 
#### Steps to reproduce
1. Клонувати репозиторій, перейти в корінь проєкту (JDK 17, Maven 3.9+).
2. Виконати: `mvn -q -B test -Dtest=DiscountCalculatorTest#shippingFeeCalculation`.
3. Переглянути звіт: `target/surefire-reports/ua.kpi.tzyapz.shopline.DiscountCalculatorTest.txt`.
Еквівалент у коді: `new DiscountCalculator().shippingFee(new BigDecimal("1500.00"))`.
 
#### Actual result
`expected: <0.00> but was: <120.00>` — «Від 1500 грн доставка безкоштовна» (`DiscountCalculatorTest.java:52`). Для 1499.99 результат 120.00 коректний.
 
#### Expected result
`0.00` для суми 1500.00 грн і більше (BL-60: «не менша за 1500.00 грн (включно)»).
 
#### Результат того самого тесту на v1
**Passed** (`surefire-v1/ua.kpi.tzyapz.shopline.DiscountCalculatorTest.txt`: у v1 падіння лише `volumeDiscountTenPercentExactBoundary` і `volumeDiscountRoundsHalfUp`; `shippingFeeCalculation` не в списку).
 
#### Environment
- Модуль: `shopline-module` 2.0.0 (v2); JDK 17, Maven 3.9, JUnit 5.10.2, Surefire 3.2.5, Linux Mint
- Місце в коді: `src/main/java/ua/kpi/tzyapz/shopline/DiscountCalculator.java`, рядок 60: `compareTo(FREE_SHIPPING_FROM) > 0`
#### Attachments
`surefire-v2/ua.kpi.tzyapz.shopline.DiscountCalculatorTest.txt`, `surefire-v1/ua.kpi.tzyapz.shopline.DiscountCalculatorTest.txt`
 
**Статус:** New · **Issue:** [#21](https://github.com/BodiaBrn/shopline-fb44/issues/21) (створено 01.12.2026)
 
---
 
## 2. Верифікація дефектів модуля v1 (Issues #13–#19)
 
Статус змінено після реального повторного виконання тестів на v2 (`mvn -q -B test`, 30.11.2026), а не за словом розробників. Порівняння — по кожному тесту. Виконавець прогону — Шандра О. (за [tasks.md](./tasks.md) та [комітом Surefire v2](https://github.com/BodiaBrn/shopline-fb44/commit/78d73642b657294565d58812d1b86dcd2d9a093c)); ІТ Барановський Б. здійснив звірку збережених звітів і оформлення верифікації. Атрибуцію уточнено 02.12.2026.

Контрольний прогін `mvn clean test` виконав Барановський Б. 02.12.2026; завершення 23:33:29 (UTC+2), 6,323 с, 37 тестів: 33 Passed, 4 Failed, 0 Errors, 0 Skipped. Поіменна звірка всіх 37 результатів з первинним прогоном Шандри О. підтвердила повний збіг. [Нові звіти](./surefire-v2/) та [первинні звіти 30.11.2026](./surefire-v2-original/) збережено окремо ([коміт 56d925c](https://github.com/BodiaBrn/shopline-fb44/commit/56d925c4d64575da98617ad2cd135f6adf239750)). Контрольний прогін виконано після коміту порогів 30.11.2026 о 20:36 (UTC+2); це не змінює історичної хронології першого прогону. Статуси Issues, затверджені за первинною верифікацією, не змінювалися.
 
| Bug ID | Issue | Вимога | Severity | Тест (v1 → v2) | Статус до | Статус після | Підстава |
|---|---|---|---|---|---|---|---|
| BUG-MOD-001 | #13 | BL-50 | Major | `volumeDiscountRoundsHalfUp`: Failed → **Failed** | Fixed | **Reopened** | `volumeDiscount` досі `RoundingMode.DOWN`; expected 116.67, was 116.66 |
| BUG-MOD-002 | #14 | BL-50 | Major | `volumeDiscountTenPercentExactBoundary`: Failed → Passed | Fixed | **Verified → Closed** | 5000.00 грн → 10 % |
| BUG-MOD-003 | #15 | BL-70 | Major | `promoCodeValidOnExpirationDay`: Failed → **Failed** | Fixed | **Reopened** | умова `!today.isBefore(expiresOn)` без змін; expected true, was false |
| BUG-MOD-004 | #16 | BL-70, BL-80 | Critical | `applyUsedSingleUsePromoCodeThrowsException`, `usedSingleUsePromoCodeWithFutureDateReturnsInvalid`: Failed → Passed (обидва) | Fixed | **Verified → Closed** | додано перевірку `singleUse && used` |
| BUG-MOD-005 | #17 | BL-10 | Minor | `addQuantityAbove99ThrowsException`: Failed → Passed | Fixed | **Verified → Closed** | `MAX_QTY` = 99 |
| BUG-MOD-006 | #18 | BL-20 | Major | `addSameSkuTwiceIncreasesQuantityOfExistingLine`: Failed → Passed | Fixed | **Verified → Closed** | кількості підсумовуються, ліміт 99 на суму |
| BUG-MOD-007 | #19 | BL-10 | Minor | `addItemWithBlankOrNullNameThrowsException`: Failed → **Failed** | Fixed | **Reopened** | перевірки `name` у `Cart.addItem` немає; виняток не кидається |
| **BUG-MOD-008** | [#21](https://github.com/BodiaBrn/shopline-fb44/issues/21) | BL-60 | Major | `shippingFeeCalculation`: **Passed → Failed** | — | **New** (регресія) | див. розділ 1 |
 
**Підсумок:** Closed — 4 (#14, #16, #17, #18); Reopened — 3 (#13, #15, #19); New (регресійний) — 1 ([BUG-MOD-008 (#21)](https://github.com/BodiaBrn/shopline-fb44/issues/21)). Відкритих після регресії: Reopened 3 + New 1 = **4**; було відкритих на v1: 7.
 
> Пастка з підсумків Surefire: падінь було 8 (v1) і стало 4 (v2). Але список зміни такий: 5 прогонів Failed → Passed, 3 прогони Failed → Failed, 1 прогін Passed → Failed. Тому 4 падіння v2 — це 3 невиправлені дефекти + 1 новий, а не «половина проблем зникла».
 
### Тексти коментарів для Issues (вставити як є)
 
Формат: статус змінює лише власник ролі «Інженер» після перевірки; затверджує Керівник (Мулявка Я.).
 
**#13 — Reopened.** `Прогін: Шандра О., 30.11.2026; звірка й оформлення: Барановський Б., 01.12.2026 — v2 (2.0.0). Кроки: mvn -q -B test -Dtest=DiscountCalculatorTest#volumeDiscountRoundsHalfUp. Фактичний результат: expected <116.67> but was <116.66> (DiscountCalculatorTest.java:45); в DiscountCalculator.volumeDiscount досі RoundingMode.DOWN. Статус: Fixed → Reopened.`
 
**#14 — Closed (verified).** `Прогін: Шандра О., 30.11.2026; звірка й оформлення: Барановський Б., 01.12.2026 — v2. Кроки: mvn -q -B test -Dtest=DiscountCalculatorTest#volumeDiscountTenPercentExactBoundary. Результат: Passed (для 5000.00 грн знижка 10 %). Статус: Fixed → Verified → Closed. Окремо: у v2 виявлено регресію в shippingFee — див. BUG-MOD-008.`
 
**#15 — Reopened.** `Прогін: Шандра О., 30.11.2026; звірка й оформлення: Барановський Б., 01.12.2026 — v2. Кроки: mvn -q -B test -Dtest=PromoCodeValidatorTest#promoCodeValidOnExpirationDay. Фактичний результат: expected <true> but was <false> (PromoCodeValidatorTest.java:87) — умова !today.isBefore(expiresOn) без змін. Статус: Fixed → Reopened.`
 
**#16 — Closed (verified).** `Прогін: Шандра О., 30.11.2026; звірка й оформлення: Барановський Б., 01.12.2026 — v2. Тести applyUsedSingleUsePromoCodeThrowsException і usedSingleUsePromoCodeWithFutureDateReturnsInvalid: Passed обидва. Статус: Fixed → Verified → Closed.`
 
**#17 — Closed (verified).** `Прогін: Шандра О., 30.11.2026; звірка й оформлення: Барановський Б., 01.12.2026 — v2. Тест addQuantityAbove99ThrowsException: Passed (MAX_QTY = 99). Статус: Fixed → Verified → Closed.`
 
**#18 — Closed (verified).** `Прогін: Шандра О., 30.11.2026; звірка й оформлення: Барановський Б., 01.12.2026 — v2. Тест addSameSkuTwiceIncreasesQuantityOfExistingLine: Passed (2 + 3 = 5, підсумок 500.00). Статус: Fixed → Verified → Closed.`
 
**#19 — Reopened.** `Прогін: Шандра О., 30.11.2026; звірка й оформлення: Барановський Б., 01.12.2026 — v2. Тест addItemWithBlankOrNullNameThrowsException: Failed, виняток IllegalArgumentException не кинуто ні для null, ні для "   " (CartTest.java:179). Cart.addItem не перевіряє name. Статус: Fixed → Reopened.`
 
---
 
## 3. Повторна перевірка відкритих дефектів demo (Issues #2–#11)

Правило спринта 5: відкриті дефекти demo, які ніхто не заявляв як виправлені, після повторної перевірки лишаються **Open** з коментарем «підтверджено на v2, <дата>»; якщо demo оновився і дефект зник — Closed (not reproducible) із зазначенням причини. Прив'язку вимог уніфіковано з матрицею простежуваності та розділом 5 звіту (основна вимога та пов'язана).

| Bug ID | Issue | Кейс | Вимога | Результат повторної перевірки | Статус після | Дата |
|---|---|---|---|---|---|---|
| BUG-001 | [#2](https://github.com/BodiaBrn/shopline-fb44/issues/2) | TC-004 | F-10 (пов'язана GUI-50) | Failed: повідомлення про мінімум 6 символів замість 8; Register не заблокована. [Коментар ІТ](https://github.com/BodiaBrn/shopline-fb44/issues/2#issuecomment-7295567048) | Open | 30.11.2026 |
| BUG-002 | [#3](https://github.com/BodiaBrn/shopline-fb44/issues/3) | TC-037 | F-140 | Failed: форма вимагає порожній TXT (0 кБ), File should be empty. [Коментар ІТ](https://github.com/BodiaBrn/shopline-fb44/issues/3#issuecomment-7295567581) | Open | 30.11.2026 |
| BUG-003 | [#4](https://github.com/BodiaBrn/shopline-fb44/issues/4) | TC-005 | F-20 | Failed: після входу My account замість My profile. [Коментар ІТ](https://github.com/BodiaBrn/shopline-fb44/issues/4#issuecomment-7295568161) | Open | 30.11.2026 |
| BUG-004 | [#5](https://github.com/BodiaBrn/shopline-fb44/issues/5) | TC-027 | GUI-30 | Failed: введення 0 блокується, але підказки Minimum quantity is 1 немає. [Коментар ІТ](https://github.com/BodiaBrn/shopline-fb44/issues/5#issuecomment-7295568690) | Open | 30.11.2026 |
| BUG-005 | [#6](https://github.com/BodiaBrn/shopline-fb44/issues/6) | TC-022 | S-20 (пов'язана GUI-10) | Passed: після Sign out та Back шапка відображає Sign in; дефект у TC-022 не відтворюється (сценарій після виходу). [Коментар ІТ](https://github.com/BodiaBrn/shopline-fb44/issues/6#issuecomment-7295569395) | Closed (not reproducible) | 30.11.2026 |
| BUG-006 | [#7](https://github.com/BodiaBrn/shopline-fb44/issues/7) | TC-033 | F-110 (пов'язана GUI-50) | Failed: Check payment активна при порожніх полях; Unknown error замість локальної валідації. [Коментар ІТ](https://github.com/BodiaBrn/shopline-fb44/issues/7#issuecomment-7295569994) | Open | 30.11.2026 |
| BUG-007 | [#8](https://github.com/BodiaBrn/shopline-fb44/issues/8) | TC-035 | GUI-10 (пов'язана F-50) | Run1 Failed → v2 Passed за кроками кейса; окрема перевірка дефекту Failed: у локалі EL категорії й підкатегорії залишаються англійською; заголовки перекладено. [Уточнення ІТ](https://github.com/BodiaBrn/shopline-fb44/issues/8#issuecomment-7359635204); [скріншот](./screenshots/BUG-007-v2.png) | Open | 01.12.2026 |
| BUG-008 | [#9](https://github.com/BodiaBrn/shopline-fb44/issues/9) | TC-011 | F-50 (пов'язана GUI-10) | Run1 Failed → v2 Passed: у Power Tools відображаються ForgeFlex Tools та MightyCraft Hardware, UUID і + Val відсутні. [Коментар ІТ](https://github.com/BodiaBrn/shopline-fb44/issues/9#issuecomment-7295429208); [скріншот](./screenshots/BUG-008-v2.png) | Closed (not reproducible) | 01.12.2026 |
| BUG-009 | [#10](https://github.com/BodiaBrn/shopline-fb44/issues/10) | TC-007 | F-30 | Failed: зелена плашка із сирим ключем page.forgot-password.confirm після Set New Password; підтверджено скріншотом від 01.12.2026. [Додаткова перевірка](https://github.com/BodiaBrn/shopline-fb44/issues/10#issuecomment-7295640498). [Скріншот](./screenshots/BUG-009-v2.png) додано в репозиторій. [Коментар ІТ](https://github.com/BodiaBrn/shopline-fb44/issues/10#issuecomment-7295570588) | Open | 30.11.2026 |
| BUG-010 | [#11](https://github.com/BodiaBrn/shopline-fb44/issues/11) | TC-021 | F-130 (пов'язана GUI-50) | Run1 Failed → v2 Passed за кроками кейса; окрема перевірка дефекту Failed: Change Password активна при порожніх полях; відсутня локальна підказка required. Появу плашки підтверджено виконавцем, точний текст на скріншоті не зафіксовано. [Уточнення ІТ](https://github.com/BodiaBrn/shopline-fb44/issues/11#issuecomment-7359635989); [скріншот](./screenshots/BUG-010-v2.png) | Open | 01.12.2026 |

Прив'язки TC-011, TC-021 і TC-035 актуалізовано за Run1 спринта 3. На v2 кроки всіх трьох кейсів проходять, але BUG-007 і BUG-010 відтворюються в окремих перевірках поза кроками кейсів, тому #8 і #11 залишаються Open; їхні статуси не змінювалися. #9 — Closed (not reproducible).

**Підсумок demo:** 8 підтверджених дефектів залишено Open; 2 дефекти закрито як Closed (not reproducible) — BUG-005 (#6, за TC-022) та BUG-008 (#9). Для BUG-009 (#10) [скріншот після надсилання форми](./screenshots/BUG-009-v2.png) (01.12.2026) збережено в репозиторії. Результати 30.11 взято з журналу регресії та уточнення виконавця щодо TC-007; перевірки 01.12 оформлено за окремими скріншотами.

Кроки відтворення беруться з відповідного Issue. Результат кожного кейсу заноситься в `regression-log.xlsx` (колонки F–H).

---

## 4. Нові регресійні дефекти demo

**Джерела:** [журнал регресії](./regression-log.md), тест-кейси С3 (TC-009, TC-023, TC-012, TC-019), [SRS 1.1](../sprint2/SRS-1.1.md). Базова копія журналу: 30.11.2026; оформлення Issues: 01.12.2026. Три підтверджені дефекти мають Passed → Failed за журналом. TC-019 уточнено 01.12.2026: Passed на актуальному маршруті /account. Нового запуску під час реєстрації не виконано; уточнення надано виконавцем.

| Bug ID | Issue | Кейс | Вимога | Severity / Priority | v1 → v2 | Фактичний результат | Статус |
|---|---|---|---|---|---|---|---|
| BUG-011 | [#23](https://github.com/BodiaBrn/shopline-fb44/issues/23) | TC-009 | GUI-50 (пов'язана F-140) | Minor / P3 | Passed → Failed | Send активна при 49 символах; червона підказка є. | New / Open |
| BUG-012 | [#24](https://github.com/BodiaBrn/shopline-fb44/issues/24) | TC-023 | GUI-50 (пов'язана U-20) | Minor / P3 | Passed → Failed | Login активна при порожніх полях; текстові підказки є. | New / Open |
| BUG-013 | [#25](https://github.com/BodiaBrn/shopline-fb44/issues/25) | TC-012 | GUI-20 (пов'язана F-40) | Minor / P3 | Passed → Failed | Out of stock під зображенням, а не поверх нього. | New / Open |
| BUG-014 | [#26](https://github.com/BodiaBrn/shopline-fb44/issues/26) | TC-019 | S-20 | — (не дефект) | Passed → Passed (уточнено) | Актуальний /account перенаправляє на логін за підтвердженням виконавця 01.12; старий hash-маршрут не є маршрутом із SRS. [Уточнення](https://github.com/BodiaBrn/shopline-fb44/issues/26#issuecomment-7295775493). | Closed (invalid / not reproducible) |

Класифікацію BUG-011/012 збережено з розділу 5; BUG-013 (Minor/P3) запропоновано за фактичним впливом, очікується рецензія. Початкову класифікацію BUG-014 скасовано для обліку підтверджених дефектів. Для BUG-012 безпосередня невідповідність — GUI-50, а U-20 пов'язана з кейсом. BUG-014 закрито: актуальний маршрут /account виконує вимогу S-20; TC-019 потрібно синхронізувати як Passed у журналі (підтвердження виконавця, окремого скріншота немає). Окремі скріншоти до нових Issues ще не прикріплено.

**Зведення трекера (01.12.2026):** 22 записи трекера за С3–С5, із них 21 підтверджений дефект і 1 відхилений запис (#26). 15 Open (11 demo + 4 модуль), 7 Closed (2 demo not reproducible + 4 модуль verified + 1 invalid). У С5 підтверджено 4 нові дефекти: 1 модульний та 3 demo.
