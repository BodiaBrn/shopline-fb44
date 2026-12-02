## 5. Дефекти

**Автор:** Костюк Вадим, скрам-майстер / рецензент (Спринт 5), група B (ФБ-44).  
**Джерела:** [GitHub Issues](https://github.com/BodiaBrn/shopline-fb44/issues), [`traceability-matrix.xlsx`](./traceability-matrix.xlsx), [`defects-regression.md`](./defects-regression.md), [`regression-log.xlsx`](./regression-log.xlsx), [`docs/sprint3/README.md`](../sprint3/README.md), [`docs/sprint4/surefire-summary.md`](../sprint4/surefire-summary.md).

### 5.1. Динаміка дефектів за Спринти 3–5

За весь цикл тестування продукту «ШопЛайн» зареєстровано **22 записи трекера**, з яких **21 підтверджений дефект** та 1 відхилений запис (`BUG-014` / `#26`):
* **Спринт 3 (demo-застосунок, `v1`):** **10** дефектів (`BUG-001`–`BUG-010`, Issues `#2`–`#11`), пов'язаних із 10 тест-кейсами прогону `Run1` (зокрема `BUG-007` за `TC-035`, `BUG-008` за `TC-011` та `BUG-010` за `TC-021`, виявлені під час перевірки відповідних сценаріїв).
* **Спринт 4 (модуль бізнес-логіки `shopline-module`, `v1`):** **7** дефектів (`BUG-MOD-001`–`BUG-MOD-007`, Issues `#13`–`#19`).
* **Спринт 5 (регресійні дефекти на версії `v2`):** **4** підтверджені нові дефекти — **1** у модулі бізнес-логіки ([`BUG-MOD-008` (`#21`)](https://github.com/BodiaBrn/shopline-fb44/issues/21)) та **3** у demo-застосунку ([`BUG-011` (`#23`)](https://github.com/BodiaBrn/shopline-fb44/issues/23), [`BUG-012` (`#24`)](https://github.com/BodiaBrn/shopline-fb44/issues/24), [`BUG-013` (`#25`)](https://github.com/BodiaBrn/shopline-fb44/issues/25)). Запис [`BUG-014` (`#26`)](https://github.com/BodiaBrn/shopline-fb44/issues/26) закрито як `invalid / not reproducible`, оскільки актуальний маршрут `/account` коректно перенаправляє гостя на сторінку входу.

**Результат верифікації на версії `v2` (станом на 01.12.2026):**
* **Модуль бізнес-логіки (`#13`–`#19` + регресія):** із 7 дефектів `v1` виправлення підтверджено для **4** (`Closed (verified)`: `#14`, `#16`, `#17`, `#18`), не підтверджено для **3** (`Reopened`: `#13`, `#15`, `#19`) та виявлено **1** нову регресію ([`BUG-MOD-008` (`#21`)](https://github.com/BodiaBrn/shopline-fb44/issues/21)). Підсумок по модулю: було **7** відкритих дефектів на `v1`, стало **4** відкритих на `v2`.
* **Demo-застосунок (`#2`–`#11` + регресії):** **2** старі дефекти закрито як `Closed (not reproducible)` (`BUG-005` / `#6` за `TC-022` та `BUG-008` / `#9` за `TC-011`); **8** старих підтверджено як `Open` (`#2`–`#5`, `#7`, `#8`, `#10`, `#11`). Разом із **3** підтвердженими регресіями demo (`#23`–`#25`) кількість відкритих дефектів demo становить **11** (загалом по продукту — **15 відкритих** і **6 закритих** підтверджених дефектів).

---

### 5.2. Зведена таблиця трекера дефектів

*(Основні та пов'язані вимоги SRS 1.1 у таблиці повністю узгоджені з матрицею простежуваності [`traceability-matrix.xlsx`](./traceability-matrix.xlsx)).*

| Bug ID | Issue | Джерело (спринт / тест) | Вимога SRS | Severity | Priority | Статус до v2 | Статус після регресії v2 |
|---|---|---|---|---|---|---|---|
| BUG-001 | [`#2`](https://github.com/BodiaBrn/shopline-fb44/issues/2) | Demo (С3, `TC-004`) | F-10 *(пов'язана GUI-50)* | Major | P1 | Open | **Open** (підтверджено 30.11) |
| BUG-002 | [`#3`](https://github.com/BodiaBrn/shopline-fb44/issues/3) | Demo (С3, `TC-037`) | F-140 | Major | P2 | Open | **Open** (підтверджено 30.11) |
| BUG-003 | [`#4`](https://github.com/BodiaBrn/shopline-fb44/issues/4) | Demo (С3, `TC-005`) | F-20 | Minor | P3 | Open | **Open** (підтверджено 30.11) |
| BUG-004 | [`#5`](https://github.com/BodiaBrn/shopline-fb44/issues/5) | Demo (С3, `TC-027`) | GUI-30 | Minor | P3 | Open | **Open** (підтверджено 30.11) |
| BUG-005 | [`#6`](https://github.com/BodiaBrn/shopline-fb44/issues/6) | Demo (С3, `TC-022`) | S-20 *(пов'язана GUI-10)* | Normal | P2 | Open | **Closed (not reproducible)** (30.11) |
| BUG-006 | [`#7`](https://github.com/BodiaBrn/shopline-fb44/issues/7) | Demo (С3, `TC-033`) | F-110 *(пов'язана GUI-50)* | Major | P2 | Open | **Open** (підтверджено 30.11) |
| BUG-007 | [`#8`](https://github.com/BodiaBrn/shopline-fb44/issues/8) | Demo (С3, `TC-035` за `Run1`) | GUI-10 *(пов'язана F-50)* | Minor | P3 | Open | **Open** (підтверджено 01.12 поза кроками кейса) |
| BUG-008 | [`#9`](https://github.com/BodiaBrn/shopline-fb44/issues/9) | Demo (С3, `TC-011` за `Run1`) | F-50 *(пов'язана GUI-10)* | Major | P2 | Open | **Closed (not reproducible)** (01.12) |
| BUG-009 | [`#10`](https://github.com/BodiaBrn/shopline-fb44/issues/10) | Demo (С3, `TC-007`) | F-30 | Normal | P2 | Open | **Open** (підтверджено 30.11, скріншот 01.12) |
| BUG-010 | [`#11`](https://github.com/BodiaBrn/shopline-fb44/issues/11) | Demo (С3, `TC-021` за `Run1`) | F-130 *(пов'язана GUI-50)* | Normal | P2 | Open | **Open** (підтверджено 01.12 поза кроками кейса) |
| BUG-MOD-001 | [`#13`](https://github.com/BodiaBrn/shopline-fb44/issues/13) | Модуль v1 (С4, `JU-21`) | BL-50 | Major | P2 | Fixed | **Reopened** |
| BUG-MOD-002 | [`#14`](https://github.com/BodiaBrn/shopline-fb44/issues/14) | Модуль v1 (С4, `JU-22`) | BL-50 | Major | P2 | Fixed | **Closed (verified)** |
| BUG-MOD-003 | [`#15`](https://github.com/BodiaBrn/shopline-fb44/issues/15) | Модуль v1 (С4, `JU-34`) | BL-70 | Major | P2 | Fixed | **Reopened** |
| BUG-MOD-004 | [`#16`](https://github.com/BodiaBrn/shopline-fb44/issues/16) | Модуль v1 (С4, `JU-27`, `JU-35`) | BL-80 *(пов'язана BL-70)* | Critical | P1 | Fixed | **Closed (verified)** |
| BUG-MOD-005 | [`#17`](https://github.com/BodiaBrn/shopline-fb44/issues/17) | Модуль v1 (С4, `JU-08`) | BL-10 | Minor | P3 | Fixed | **Closed (verified)** |
| BUG-MOD-006 | [`#18`](https://github.com/BodiaBrn/shopline-fb44/issues/18) | Модуль v1 (С4, `JU-09`) | BL-20 | Major | P2 | Fixed | **Closed (verified)** |
| BUG-MOD-007 | [`#19`](https://github.com/BodiaBrn/shopline-fb44/issues/19) | Модуль v1 (С4, `JU-04`) | BL-10 | Minor | P3 | Fixed | **Reopened** |
| **BUG-MOD-008** | [`#21`](https://github.com/BodiaBrn/shopline-fb44/issues/21) | **Регресія v2 (С5, `JU-16`)** | **BL-60** | **Major** | **P2** | — | **New (Open, регресія v2)** |
| **BUG-011** | [`#23`](https://github.com/BodiaBrn/shopline-fb44/issues/23) | **Регресія demo (С5, `TC-009`)** | **GUI-50 *(пов'язана F-140)*** | **Minor** | **P3** | — | **New (Open)** |
| **BUG-012** | [`#24`](https://github.com/BodiaBrn/shopline-fb44/issues/24) | **Регресія demo (С5, `TC-023`)** | **GUI-50 *(пов'язана U-20)*** | **Minor** | **P3** | — | **New (Open)** |
| **BUG-013** | [`#25`](https://github.com/BodiaBrn/shopline-fb44/issues/25) | **Регресія demo (С5, `TC-012`)** | **GUI-20 *(пов'язана F-40)*** | **Minor** | **P3** | — | **New (Open)** |
| **BUG-014** | [`#26`](https://github.com/BodiaBrn/shopline-fb44/issues/26) | **Регресія demo (С5, `TC-019`)** | **S-20** | — | — | — | **Closed (invalid / not reproducible)**; виключено зі статистики |

---

### 5.3. Розподіл дефектів за Severity та Priority

*Зведення за 21 підтвердженим дефектом станом на 01.12.2026 (відхилений запис `#26` до розподілу не входить); числа повністю узгоджені з матрицею простежуваності та Розділом 8 звіту.*

| Рівень Severity | Усі дефекти (21) | Відкриті після v2 (15) | Рівень Priority | Усі дефекти (21) | Відкриті після v2 (15) |
|---|---:|---:|---|---:|---:|
| Blocker | 0 | 0 | P1 | 2 | 1 |
| Critical | 1 | 0 | P2 | 11 | 7 |
| Major | 9 | 6 | P3 | 8 | 7 |
| Normal | 3 | 2 | | | |
| Minor | 8 | 7 | | | |
| Trivial | 0 | 0 | | | |
| **Разом** | **21** | **15** | **Разом** | **21** | **15** |

**Інтерпретація:** єдиний дефект рівня `Critical` (`BUG-MOD-004` / `#16`, багаторазове використання одноразового промокоду) успішно усунуто у версії `v2`. Проте серед **15 відкритих дефектів** залишаються **6 дефектів рівня `Major`** (зокрема 3 у модулі бізнес-логіки — 2 `Reopened` та 1 регресійний [`BUG-MOD-008` (`#21`)](https://github.com/BodiaBrn/shopline-fb44/issues/21)) і 1 дефект високого пріоритету `P1` (`BUG-001` / `#2`), що унеможливлює випуск продукту без доопрацювання.

---

### 5.4. Показовий звіт про регресійний дефект (повний формат)

* **[BUG-MOD-008] Регресія v2: безкоштовна доставка не діє при сумі рівно 1500.00 грн**
* **Severity / Priority:** `Major` / `P2` · **Статус:** `New` (`Open`) · **Issue:** [`#21`](https://github.com/BodiaBrn/shopline-fb44/issues/21)
* **Linked Test / Requirement:** `DiscountCalculatorTest.shippingFeeCalculation` (`JU-16`, рядок 52; на `v1` — `Passed`, на `v2` — `Failed`) / `BL-60`
* **Environment:** `shopline-module` 2.0.0 (`v2`), JDK 17, Maven 3.9, JUnit 5.10.2, Surefire 3.2.5; файл `src/main/java/ua/kpi/tzyapz/shopline/DiscountCalculator.java` (рядок 60).
* **Description:** У коміті версії `v2` розробники разом із виправленням порогу знижки (`#14`) змінили оператор порівняння в методі `DiscountCalculator.shippingFee` із `>=` на `>`. Згідно з вимогою `BL-60`, доставка має бути безкоштовною при сумі замовлення після знижок **не менше 1500.00 грн включно**. На граничному значенні `1500.00 грн` покупець помилково отримує нарахування `120.00 грн` за доставку.
* **Preconditions:** Репозиторій `shopline-fb44` із підключеним модулем `shopline-module` `v2` (`2.0.0`); встановлено JDK 17 та Maven 3.9+.
* **Steps to reproduce:**
  1. Відкрити термінал у корені репозиторію проєкту.
  2. Виконати команду `mvn -q -B test -Dtest=DiscountCalculatorTest#shippingFeeCalculation` (еквівалентний виклик у коді: `new DiscountCalculator().shippingFee(new BigDecimal("1500.00"))`).
  3. Відкрити звіт `docs/sprint5/surefire-v2/ua.kpi.tzyapz.shopline.DiscountCalculatorTest.txt`.
* **Actual result:** Тест падає з помилкою `AssertionFailedError: Від 1500 грн доставка безкоштовна ==> expected: <0.00> but was: <120.00>`.
* **Expected result:** Метод `shippingFee(1500.00)` повертає `0.00` згідно з правилом `BL-60`; тест завершується зі статусом `Passed` (як у базовому прогоні `surefire-v1/`).
* **Attachments:** [`docs/sprint5/surefire-v2/ua.kpi.tzyapz.shopline.DiscountCalculatorTest.txt`](./surefire-v2/ua.kpi.tzyapz.shopline.DiscountCalculatorTest.txt), [`docs/sprint5/defects-regression.md`](./defects-regression.md).
