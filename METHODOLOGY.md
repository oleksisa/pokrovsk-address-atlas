# Методологія / Methodology

## Українською

1. **Нормалізація адрес.** Узгодження населеного пункту, типу адресного об’єкта, сучасної назви, історичних варіантів і номера. Збіг назви без підтвердження належності не є достатньою умовою об’єднання.
2. **Інтеграція джерел.** Зіставлення адресного каталогу, геокодованих точок та наявної геометрії. Зберігаються вихідні ідентифікатори й походження даних у дослідницькому середовищі.
3. **Просторова валідація.** Перевірка входження точки в полігон, відстані та конфліктів між адресами. Найближчий контур сам по собі не доводить належність. Спільні й схематичні контури позначаються як такі; межі окремих будинків можуть залишатися непідтвердженими.
4. **Контроль якості.** Повторний аналіз робочих індексів, існування ідентифікаторів геометрії, дублікатів, валідності полігонів і контрольних лічильників. Сумнівні зв’язки не видаються за підтверджені.
5. **Документальні відомості про стан.** Відокремлення заяв, підтверджених станів та суперечливих відомостей. Для підтвердженого стану зберігається найраніша документально встановлена дата; невідомі дати не вигадуються.
6. **Версіонування.** Контрольні звіти та архіви дослідницьких етапів. Відкритий реліз містить лише зведені результати.

### Метрики

Покриття = адреси з прив’язкою / усі адреси опрацьованої вибірки × 100%. Для v302.3: 6 227 / 6 641 × 100% = 93,77%. Прив’язка не дорівнює незалежному підтвердженню фізичної межі будинку. Просторові прапорці понад 5 м — підстава для додаткової перевірки, а не автоматичний доказ помилки.

### Обмеження

414 адрес залишаються невирішеними, 138 прив’язок мають відхилення понад 5 м. У STAGE302.3 не проводилося візуального тестування HTML у браузері та прямого читання оновленої офіційної таблиці. Результати не слід використовувати як офіційне підтвердження стану нерухомості.

## English

The research workflow normalizes settlement, street type, current and historical names, and house numbers; integrates address points and footprint geometry; reviews point-in-polygon relations, distances and conflicts; retains provisional/shared links as such; and validates runtime indexes, geometry IDs and release counts. Documentary status records retain the earliest substantiated date. No missing date or coordinate is invented. Coverage is calculated only over the processed subset. The public release exposes aggregate results, not the underlying geospatial records.

The snapshot has 414 unresolved addresses and 138 links flagged for distances above 5 m. A link is not independent verification of a building boundary. Stage 302.3 did not include a browser test or direct access to the updated official table.
