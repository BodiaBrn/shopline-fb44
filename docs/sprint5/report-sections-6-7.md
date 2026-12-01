# Звіт про якість продукту — розділи 6 і 7 (чернетка Інженера з тестування)
 
> Автор: Барановський Б. (ІТ, Спринт 5). Місця, позначені **[ЗАПОВНИТИ]**, залежать від прогонів на demo, які ще не виконані, і від чисел матриці/плану регресії. Усі решта числа взяті зі звітів Surefire і журналу.
 
---
 
## 6. Автоматизація
 
**Суть.** Автонабір складається з 34 JUnit 5 методів (37 прогонів Surefire) для модуля бізнес-логіки та 8 UI-сценаріїв Selenium WebDriver для demo-застосунку. Він перевіряє правила BL-10…BL-80 (BL-30 вилучено з SRS) і шість наскрізних сценаріїв (пошук, вхід, кошик, оформлення, контактна форма).
 
### 6.1. Склад набору
 
| Рівень | Клас | Прогонів | Вимоги |
|---|---|---:|---|
| JUnit 5 | `CartTest` | 14 | BL-10, BL-20, BL-40 |
| JUnit 5 | `DiscountCalculatorTest` | 10 | BL-50, BL-60 |
| JUnit 5 | `PromoCodeValidatorTest` | 13 | BL-70, BL-80 |
| WebDriver (`@Tag("ui")`) | `SearchUiTest`, `LoginUiTest`, `CartUiTest`, `CheckoutUiTest` | 8 (по 2 в класі) | F-20, F-60, F-80, F-90, F-100, F-110, F-120, F-140, GUI-20, GUI-50, GUI-60, GUI-70, GUI-90 |
| **Разом** | | **45** | |
 
Детальний опис сценаріїв і локаторів — [`../sprint4/ui-scenarios.md`](../sprint4/ui-scenarios.md); матриця «правило BL → тест» — [`../sprint4/coverage-matrix.md`](../sprint4/coverage-matrix.md).
 
### 6.2. Структура репозиторію
`src/main/java/ua/kpi/tzyapz/shopline/` — модуль (`Cart`, `DiscountCalculator`, `PromoCode`, `PromoCodeValidator`); `src/test/java/.../` — юніт-тести; `src/test/java/.../ui/` — WebDriver-тести; `selenium-ide/` — записані сценарії; `pom.xml` — JUnit 5.10.2, Selenium 4.21.0, Surefire 3.2.5. UI-тести за замовчуванням виключені (`excludedGroups=ui`).
 
### 6.3. Як запустити (JDK 17+, Maven 3.9+, Chrome)
 
| Мета | Команда | Очікувано на v2 |
|---|---|---|
| Юніт-тести | `mvn -q -B test` | `Tests run: 37, Failures: 4` |
| Лише UI на demo | `mvn clean test -Dgroups=ui -DexcludedGroups=""` | `Tests run: 8, Failures: 0` (на момент 21.11) |
| Усе разом | `mvn clean test -DexcludedGroups=none` | `Tests run: 45` |
 
Звіти — `target/surefire-reports/`; збережені копії — `docs/sprint5/surefire-v1/`, `surefire-v2/`.
 
### 6.4. Результати на v1 (базова лінія, 21.11.2026)
Юніт-тести: 37 прогонів, 29 passed, 8 failed — 7 унікальних дефектів (BUG-MOD-001…007, Issues #13–#19). UI: 8 з 8 passed. **Інтерпретація:** автонабір знайшов 7 дефектів модуля до релізу; UI-сценарії стабільні й слугують регресійною мережею для demo.
 
---
 
## 7. Регресія
 
**Суть.** Версія 2 виправила 4 з 7 дефектів модуля, 3 лишились, і одне виправлення зламало раніше робочу функцію (регресія [BUG-MOD-008 (#21)](https://github.com/BodiaBrn/shopline-fb44/issues/21)).
 
### 7.1. План і склад регресійного набору
План, пороги go/no-go та дати прогонів — [`regression-plan.md`](./regression-plan.md) (Керівник тестування; зафіксовано до першого прогону v2). У регресію входить 100 % кейсів спринта 3 і 100 % автонабору спринта 4:
 
| Частина набору | Кількість | Виконання | Де результат |
|---|---:|---|---|
| Ручні кейси спринта 3 (TC-001…TC-037) | 37 | demo, поточний стан; TC-001…018 — Барановський, TC-019…037 — Алферов | `regression-log.xlsx` |
| JUnit 5 на модулі v2 | 37 прогонів | `mvn -q -B test`, 30.11.2026 | `surefire-v2/`, журнал |
| WebDriver на demo | 8 | `-Dgroups=ui` | журнал |
| **Разом** | **82** | | |
 
### 7.2. Порівняння Surefire v1 / v2 (по кожному тесту)
 
| Тип переходу | Прогонів | Тести |
|---|---:|---|
| Passed → Passed (стабільно) | 28 | решта набору |
| Failed → Passed (виправлено) | 5 | `addQuantityAbove99`, `addSameSkuTwice…`, `volumeDiscountTenPercentExactBoundary`, `applyUsedSingleUse…`, `usedSingleUse…WithFutureDate…` |
| Failed → Failed (не виправлено) | 3 | `addItemWithBlankOrNullName…`, `volumeDiscountRoundsHalfUp`, `promoCodeValidOnExpirationDay` |
| **Passed → Failed (регресія)** | **1** | **`shippingFeeCalculation`** |
 
Підсумок: v1 — 37 / 29 passed / 8 failed (pass rate 78,4 %); v2 — 37 / 33 / 4 (**89,2 %**). Перевірка узгодженості: 29 + 5 − 1 = 33. Повна таблиця — [`surefire-comparison.md`](./surefire-comparison.md). **Інтерпретація:** падінь стало вдвічі менше (8 → 4), але це не «половина проблем зникла»: 3 з 4 падінь — старі невиправлені дефекти, 1 — новий.
 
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
 
**Нові дефекти demo (Passed → Failed за журналом):** BUG-011 [#23](https://github.com/BodiaBrn/shopline-fb44/issues/23) (TC-009, GUI-50), BUG-012 [#24](https://github.com/BodiaBrn/shopline-fb44/issues/24) (TC-023, GUI-50), BUG-013 [#25](https://github.com/BodiaBrn/shopline-fb44/issues/25) (TC-012, GUI-20). BUG-014 [#26](https://github.com/BodiaBrn/shopline-fb44/issues/26) закрито як invalid: актуальний /account перенаправляє на логін за підтвердженням виконавця; TC-019 — Passed (потрібна синхронізація журналу). Разом із модульним #21 — 4 підтверджені нові дефекти; див. [розділ 4 defects-regression.md](./defects-regression.md).
 
### 7.5. Результати ручних кейсів і UI на поточному demo
**[ЗАПОВНИТИ після прогону]**: passed / failed / blocked за `regression-log.xlsx`, аркуш «Підсумок»; кожен Failed — з посиланням на дефект; кожен Blocked — з причиною. На v1 (27.10.2026) ручні кейси: 37 / 30 passed / 7 failed.
 
### 7.6. Висновок розділу
На v2 JUnit-набір дає pass rate 89,2 % проти 78,4 % на v1, але 4 дефекти лишаються відкритими (3 Reopened + 1 регресія). Для рішення go/no-go це сигнал про невиконання критерію «усі регресійні дефекти закрито» (див. `regression-plan.md`, розділ 9 звіту).
 
---
 
## Слайд 8. «Регресія: до/після» (1,5 хв, доповідає Барановський)
 
1. **Що порівняли:** Surefire v1 і v2 по кожному тесту, а не за підсумком.
2. **Цифри:** v1 — 8 падінь, v2 — 4; виправлено 5 прогонів (4 дефекти), не виправлено 3 (3 дефекти → Reopened), нова регресія 1.
3. **Регресійний дефект:** [BUG-MOD-008 (#21)](https://github.com/BodiaBrn/shopline-fb44/issues/21), `shippingFeeCalculation`, Passed → Failed, `>=` → `>` у `DiscountCalculator.java:60`; BL-60, Major.
4. **Висновок:** кількість падінь зменшилась удвічі, але v2 не краща «за підсумком»: 4 відкриті дефекти.
### Живий запуск на захисті (слайд 7 / слайд 8)
`mvn -q -B test` → очікується `Tests run: 37, Failures: 4`. Показати у виводі `shippingFeeCalculation` і `promoCodeValidOnExpirationDay`. Резерв: скриншот `surefire-v2/*.txt` на випадок відсутності інтернету (Maven-залежності мають бути завантажені заздалегідь: `mvn -q -B dependency:resolve`).
 
