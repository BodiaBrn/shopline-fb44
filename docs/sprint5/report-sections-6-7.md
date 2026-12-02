# Звіт про якість продукту — розділи 6 і 7 (Інженер з тестування)
 
> Автор: Барановський Б. (ІТ, Спринт 5). Актуалізовано за результатами повторного прогону UI 02.12.2026 і фінального зрізу журналу регресії. Результати JUnit актуалізовано за контрольним прогоном Барановського Б. 02.12.2026; первинні Surefire-звіти Шандри О. збережено окремо.
 
---
 
## 6. Автоматизація
 
**Суть.** Автонабір складається з 34 JUnit 5 методів (37 прогонів Surefire) для модуля бізнес-логіки та 8 UI-сценаріїв Selenium WebDriver для demo-застосунку. Він перевіряє правила BL-10…BL-80 (BL-30 вилучено з SRS) та п'ять груп UI-сценаріїв (пошук, вхід, кошик, оформлення, контактна форма).
 
### 6.1. Склад набору
 
| Рівень | Клас | Прогонів | Вимоги |
|---|---|---:|---|
| JUnit 5 | `CartTest` | 14 | BL-10, BL-20, BL-40 |
| JUnit 5 | `DiscountCalculatorTest` | 10 | BL-50, BL-60 |
| JUnit 5 | `PromoCodeValidatorTest` | 13 | BL-70, BL-80 |
| WebDriver (`@Tag("ui")`) | `SearchUiTest`, `LoginUiTest`, `CartUiTest`, `CheckoutUiTest` | 8 (по 2 в класі) | F-20, F-50, F-60, F-80, F-90, F-100, F-110, F-140, GUI-20, GUI-50, GUI-60, GUI-70, GUI-90 (прив'язка до вимог, у тому числі часткове покриття) |
| **Разом** | | **45** | |
 
Детальний опис сценаріїв і локаторів — [`../sprint4/ui-scenarios.md`](../sprint4/ui-scenarios.md); матриця «правило BL → тест» — [`../sprint4/coverage-matrix.md`](../sprint4/coverage-matrix.md).
 
### 6.2. Структура репозиторію
`src/main/java/ua/kpi/tzyapz/shopline/` — модуль (`Cart`, `DiscountCalculator`, `PromoCode`, `PromoCodeValidator`); `src/test/java/.../` — юніт-тести; `src/test/java/.../ui/` — WebDriver-тести; `selenium-ide/` — записані сценарії; `pom.xml` — JUnit 5.10.2, Selenium 4.21.0, Surefire 3.2.5. UI-тести за замовчуванням виключені (`excludedGroups=ui`).
 
### 6.3. Як запустити (JDK 17+, Maven 3.9+, Chrome)
 
| Мета | Команда | Очікувано на v2 |
|---|---|---|
| Юніт-тести | `mvn -q -B test` | `Tests run: 37, Failures: 4` |
| Лише UI на demo | `mvn clean test -Dgroups=ui -DexcludedGroups=""` | `Tests run: 8, Failures: 1, Errors: 0, Skipped: 0` (фактично 02.12.2026; BUG-003) |
| Усе разом | `mvn clean test -DexcludedGroups=none` | `Tests run: 45` (очікувано 5 падінь за окремими прогонами; спільний прогін не підтверджено) |
 
Звіти — `target/surefire-reports/`; збережені копії — `docs/sprint5/surefire-v1/`, [`surefire-v2/`](./surefire-v2/) (контрольний прогін 02.12.2026), [`surefire-v2-original/`](./surefire-v2-original/) (30.11.2026), [`webdriver-v2/`](./webdriver-v2/) (02.12.2026) та [`webdriver-v2-original/`](./webdriver-v2-original/) (попередній прогін).
 
### 6.4. Результати на v1 (базова лінія, 22.11.2026)
Юніт-тести: 37 прогонів, 29 passed, 8 failed — 7 унікальних дефектів (BUG-MOD-001…007, Issues #13–#19). Окрема базова лінія UI на demo від 21.11.2026: 8 з 8 passed за тодішніми очікуваннями. UI-03 тоді перевіряв заголовок My account, тому його Passed не доводив виконання F-20. **Інтерпретація:** автонабір знайшов 7 дефектів модуля; історичний UI-результат збережено без ретроспективної зміни.
 
---
 
## 7. Регресія
 
**Суть.** Версія 2 виправила 4 з 7 дефектів модуля, 3 лишились, і одне виправлення зламало раніше робочу функцію (регресія [BUG-MOD-008 (#21)](https://github.com/BodiaBrn/shopline-fb44/issues/21)).
 
### 7.1. План і склад регресійного набору
План, пороги go/no-go та дати прогонів — [`regression-plan.md`](./regression-plan.md) (Керівник тестування). У регресію входить 100 % кейсів спринта 3 і 100 % автонабору спринта 4:
 
| Частина набору | Кількість | Виконання | Де результат |
|---|---:|---|---|
| Ручні кейси спринта 3 (TC-001…TC-037) | 37 | demo, поточний стан; ТА — TC-001…005 і TC-024…037 (Алферов), ІТ — TC-006…023 (Барановський) | `regression-log.xlsx` |
| JUnit 5 на модулі v2 | 37 прогонів | `mvn clean test`, 02.12.2026, Барановський Б. | `surefire-v2/`, журнал; історичний прогін 30.11 — `surefire-v2-original/` |
| WebDriver на demo | 8 | `mvn clean test -Dgroups=ui -DexcludedGroups=""`, 02.12.2026, Барановський Б. | `webdriver-v2/`, журнал |
| **Разом** | **82** | | |
 
### 7.2. Порівняння Surefire v1 / v2 (по кожному тесту)
 
| Тип переходу | Прогонів | Тести |
|---|---:|---|
| Passed → Passed (стабільно) | 28 | решта набору |
| Failed → Passed (виправлено) | 5 | `addQuantityAbove99`, `addSameSkuTwice…`, `volumeDiscountTenPercentExactBoundary`, `applyUsedSingleUse…`, `usedSingleUse…WithFutureDate…` |
| Failed → Failed (не виправлено) | 3 | `addItemWithBlankOrNullName…`, `volumeDiscountRoundsHalfUp`, `promoCodeValidOnExpirationDay` |
| **Passed → Failed (регресія)** | **1** | **`shippingFeeCalculation`** |
 
Підсумок: v1 — 37 / 29 passed / 8 failed (pass rate 78,4 %); v2 — 37 / 33 / 4 (**89,2 %**). Перевірка узгодженості: 29 + 5 − 1 = 33. Повна таблиця — [`surefire-comparison.md`](./surefire-comparison.md). **Інтерпретація:** падінь стало вдвічі менше (8 → 4), але це не «половина проблем зникла»: 3 з 4 падінь — старі невиправлені дефекти, 1 — новий.
 
Контрольний прогін `mvn clean test` виконав Барановський Б. 02.12.2026; завершення 23:33:29 (UTC+2), 6,323 с, 37 тестів: 33 Passed, 4 Failed, 0 Errors, 0 Skipped. Поіменна звірка всіх 37 результатів з первинним прогоном Шандри О. підтвердила повний збіг. [Нові звіти](./surefire-v2/) та [первинні звіти 30.11.2026](./surefire-v2-original/) збережено окремо ([коміт 56d925c](https://github.com/BodiaBrn/shopline-fb44/commit/56d925c4d64575da98617ad2cd135f6adf239750)). Контрольний прогін виконано після коміту порогів 30.11.2026 о 20:36 (UTC+2); це не змінює історичної хронології першого прогону.

### 7.3. Верифікація виправлень
 
| Дефект | Issue | Severity | Статус після регресії |
|---|---|---|---|
| BUG-MOD-002 (знижка 10 % від 5000) | #14 | Major | Closed (verified) |
| BUG-MOD-004 (одноразовий промокод) | #16 | Critical | Closed (verified) |
| BUG-MOD-005 (кількість > 99) | #17 | Minor | Closed (verified) |
| BUG-MOD-006 (злиття однакових sku) | #18 | Major | Closed (verified) |
| BUG-MOD-001 (округлення HALF_UP) | #13 | Major | **Reopened** |
| BUG-MOD-003 (промокод у день завершення) | #15 | Major | **Reopened** |
| BUG-MOD-007 (порожня назва товару) | #19 | Minor | **Reopened** |
 
Підстави для кожної зміни статусу — [`defects-regression.md`](./defects-regression.md). Найнебезпечніший з виправлених (Critical #16) закрито; з відкритих два Major стосуються грошей (округлення знижки, межа дії промокоду).
Повторна перевірка відкритих дефектів demo (#2–#11): **8 Open**, **2 Closed (not reproducible)** (#6 за TC-022 та #9); докази й обмеження — у [розділі 3 defects-regression.md](./defects-regression.md).
 
### 7.4. Регресійний дефект v2
**[BUG-MOD-008 (#21)](https://github.com/BodiaBrn/shopline-fb44/issues/21)** (Major, P2, BL-60): тест `DiscountCalculatorTest.shippingFeeCalculation` проходив на v1 і падає на v2 — для суми 1500.00 грн доставка 120.00 замість 0.00 (`expected: <0.00> but was: <120.00>`). Причина: у `shippingFee` оператор `>=` замінено на `>` (`DiscountCalculator.java:60`). Повний звіт — [`defects-regression.md`](./defects-regression.md). **Інтерпретація:** виправлення #14 торкнулося сусіднього методу і зламало робочу вимогу; без регресійного набору це лишилося б непоміченим.
 
**Нові дефекти demo (Passed → Failed за журналом):** BUG-011 [#23](https://github.com/BodiaBrn/shopline-fb44/issues/23) (TC-009, GUI-50), BUG-012 [#24](https://github.com/BodiaBrn/shopline-fb44/issues/24) (TC-023, GUI-50), BUG-013 [#25](https://github.com/BodiaBrn/shopline-fb44/issues/25) (TC-012, GUI-20). BUG-014 [#26](https://github.com/BodiaBrn/shopline-fb44/issues/26) закрито як invalid: актуальний /account перенаправляє на логін за підтвердженням виконавця; TC-019 — Passed після повторної перевірки 01.12.2026. Разом із модульним #21 — 4 підтверджені нові дефекти; див. [розділ 4 defects-regression.md](./defects-regression.md).
 
### 7.5. Результати ручних кейсів і UI на поточному demo
За актуальним зрізом журналу регресії після повторних прогонів UI та JUnit 02.12.2026:

| Набір | v1 Passed / Failed | v2 Passed / Failed | Pass Rate v2 |
|---|---:|---:|---:|
| Ручні (37) | 27 / 10 | 28 / 9 | 75,7 % |
| JUnit (37) | 29 / 8 | 33 / 4 | 89,2 % |
| WebDriver (8) | 8 / 0 | 7 / 1 | 87,5 % |
| **Разом (82)** | **64 / 18** | **68 / 14** | **82,9 %** |

Blocked = 0, Skipped = 0; виконано 82 з 82 (100 %). Загальний Pass Rate: 68 / 82 × 100 % = 82,9 % (v1: 64 / 82 = 78,0 %; приріст +4,9 в.п.). Усі 14 Failed мають посилання на Issues.

**Переходи за журналом:** Passed → Passed — 59; Failed → Passed — 9; Failed → Failed — 9; Passed → Failed — 5. З останніх п'яти переходів чотири — підтверджені нові регресійні дефекти (#21, #23–#25); п'ятий — UI-03, який виявив уже відомий BUG-003 (#4) після виправлення очікуваного результату за F-20, а не новий дефект.

Базову лінію ручних кейсів уточнено за Run1 спринта 3: TC-011 (#9), TC-021 (#11) і TC-035 (#8) мали Failed, а на v2 їхні кроки проходять. #8 і #11 залишаються Open, оскільки дефекти відтворюються поза кроками відповідних кейсів. Тому Failed → Passed означає зміну результату кейса, а не обов'язково виправлення дефекту. У README спринта 3 наводилося 30/7; для метрик використано Run1 (27/10, 73,0 %).

**UI-03 / TC-005.** За [рішенням КТ у #4](https://github.com/BodiaBrn/shopline-fb44/issues/4#issuecomment-7310423625) тест перевіряє розділ My profile після прямого відкриття форми входу. Прогін 02.12.2026 завершився о 20:36:53 (UTC+2), виконавець Барановський Б.: 8 тестів, 1 failure, 0 errors, 0 skipped; фактично `https://practicesoftwaretesting.com/account` замість очікуваного `/account/profile`. [Доказ Surefire](./webdriver-v2/TEST-ua.kpi.tzyapz.shopline.ui.LoginUiTest.xml). Початковий прогін збережено як історичний доказ.

**UI-08 / TC-009.** Автотест Passed перевіряє повідомлення про мінімум 50 символів, але не блокування Send за GUI-50; ручний Failed підтверджує BUG-011 (#23).
 
### 7.6. Висновок розділу
На v2 JUnit-набір дає pass rate 89,2 % проти 78,4 % на v1, але 4 дефекти модуля лишаються відкритими (3 Reopened + 1 регресія). Сукупний Pass Rate 82,9 % не досягає порогу К3 ≥ 90 %; К4 (0 відкритих регресійних дефектів) не виконано через чотири нові підтверджені дефекти. К5 виконано: 82/82, 100 %. Відомий BUG-003 лишається Open. За К4 — NO-GO; фінальне рішення належить КТ (див. `regression-plan.md`, розділ 9 звіту).
 
---
 
## Слайд 8. «Регресія: до/після» (1,5 хв, доповідає Барановський)
 
1. **Що порівняли:** Surefire v1 і v2 по кожному тесту, а не за підсумком.
2. **Цифри:** v1 — 8 падінь, v2 — 4; виправлено 5 прогонів (4 дефекти), не виправлено 3 (3 дефекти → Reopened), нова регресія 1.
3. **Регресійний дефект:** [BUG-MOD-008 (#21)](https://github.com/BodiaBrn/shopline-fb44/issues/21), `shippingFeeCalculation`, Passed → Failed, `>=` → `>` у `DiscountCalculator.java:60`; BL-60, Major.
4. **Висновок:** для модуля падінь стало вдвічі менше, але 4 дефекти модуля відкриті. Усього v1: 64 Passed / 18 Failed з 82 (78,0 %); v2: 68 Passed / 14 Failed (82,9 %), UI 7/1. Ручні v1: 27/10. П'ять переходів P→F — чотири нові регресії та відомий BUG-003 після уточнення UI-03; К4 не виконано.
### Живий запуск на захисті (слайд 7 / слайд 8)
`mvn -q -B test` → очікується `Tests run: 37, Failures: 4`. Показати у виводі `shippingFeeCalculation` і `promoCodeValidOnExpirationDay`. Резерв: скриншот `surefire-v2/*.txt` на випадок відсутності інтернету (Maven-залежності мають бути завантажені заздалегідь: `mvn -q -B dependency:resolve`).
 
