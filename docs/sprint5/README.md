# Спринт 5 — Регресія і звіт про якість

**Продукт:** П1 «ШопЛайн» (ShopLine) · **Команда:** B, ФБ-44 · **Фінальний зріз:** 02.12.2026.

**Рішення КТ: NO-GO.** Виконано 82/82 (100%); 68 Passed, 14 Failed, Pass Rate 82,9%; покриття 33/42 (78,6%), High 22/24 (91,7%); 4 відкриті регресії (#21, #23–#25), 0 відкритих Blocker/Critical. UI-03 виправлено та перезапущено 02.12: Failed, підтверджено BUG-003 (#4), не нова регресія.

## Навігація по інкременту

| Артефакт | Призначення |
|---|---|
| [GitHub Issues](https://github.com/BodiaBrn/shopline-fb44/issues) | Трекер дефектів, докази верифікації та статуси |
| [Звіт про якість (DOCX)](./quality-report.docx) | Титул, резюме, розділи 1–9, матриця та висновок аудитора |
| [Резюме](./report-front-matter.md), [розділ 9](./report-section-9.md) | Рішення КТ та критерії Go/No-Go |
| [План регресії](./regression-plan.md) | Обсяг, 19/18, хронологія, критерії та пороги |
| [Журнал XLSX](./regression-log.xlsx), [робочий журнал](./regression-log.md) | 82 поіменні перевірки v1/v2 |
| [Матриця XLSX](./traceability-matrix.xlsx), [робоча матриця](./traceability-matrix.md) | Вимоги → тести → результати → дефекти; непокриті вимоги |
| [Surefire v1](./surefire-v1/), [Surefire v2](./surefire-v2/), [порівняння](./surefire-comparison.md) | 37 модульних прогонів на кожній версії |
| [WebDriver v2](./webdriver-v2/), [первинні звіти](./webdriver-v2-original/) | Фінальний UI-прогін від 02.12 та історичний результат |
| [Реєстр верифікації](./defects-regression.md), [скриншоти](./screenshots/) | Підстави зміни статусів та докази дефектів |
| [Розділи 1–3](./report-sections-1-3.md), [4](./report-section-4.md), [5](./report-section-5.md), [6–7](./report-sections-6-7.md), [8](./report-section-8.md) | Вихідні матеріали звіту |
| [Висновок аудитора](./auditor-opinion.md), [чек-лист рецензування](./review-checklist.md) | Незалежний аудит і контроль якості артефактів |
| [Презентація (PDF)](./presentation.pdf) | 10 слайдів до захисту |
| [Розподіл задач](./tasks.md) | Відповідальні, план/факт і статуси робіт |
| [Ретроспектива семестру](./retro-semester.md) | Окремий протокол Start/Stop/Continue |

**Джерела базової лінії:** [SRS 1.1](../sprint2/SRS-1.1.md), [ручні кейси](../sprint3/test-cases.md), [UI-сценарії](../sprint4/ui-scenarios.md).