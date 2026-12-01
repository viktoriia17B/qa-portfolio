# 🛒 SauceDemo E-Commerce Storefront — QA Manual & Gray-Box Testing Project

[![QA Testing](https://img.shields.io/badge/Role-QA_Manual_%2F_Gray--Box_Engineer-blue.svg)](#)
[![Application](https://img.shields.io/badge/Target-Shopify_Storefront-96bf48.svg?logo=shopify&logoColor=white)](https://sauce-demo.myshopify.com/)
[![Documentation](https://img.shields.io/badge/Docs-Google_Sheets-34A853.svg?logo=googlesheets&logoColor=white)](https://docs.google.com/spreadsheets/d/1zap12LKoAyAgU-BIlhZ0P4baVU2k3ds_g0f-1FYcWCQ/edit?usp=sharing)
[![Jira](https://img.shields.io/badge/Bug_Tracking-Jira_Software-0052CC.svg?logo=jira&logoColor=white)](https://viktoriayarmolenko17.atlassian.net/)
[![Test Cycle](https://img.shields.io/badge/Execution-100%25_Completed_(42_TCs)-brightgreen.svg)](#)
[![Pass Rate](https://img.shields.io/badge/Pass_Rate-92.9%25-success.svg)](#)
[![Defects](https://img.shields.io/badge/Defects-2_Logged_(1_Major%2C_1_Minor)-orange.svg)](#)
[![Release Decision](https://img.shields.io/badge/Release_Status-CONDITIONAL_PASS-yellow.svg)](#)

---

## 📑 Зміст (Table of Contents)

1. [📌 Огляд проєкту (Project Overview)](#-огляд-проєкту-project-overview)
2. [🔄 Процес тестування (STLC Workflow)](#-процес-тестування-stlc-workflow)
3. [🎯 Обсяг тестування (Testing Scope)](#-обсяг-тестування-testing-scope)
4. [🛠️ Стек та інструменти (Tools & Environment)](#️-стек-та-інструменти-tools--environment)
5. [📊 Ключові метрики тестування (Test Metrics)](#-ключові-метрики-тестування-test-metrics)
6. [📂 Розподіл тест-сьютів (Test Suites Breakdown)](#-розподіл-тест-сьютів-test-suites-breakdown)
7. [🔍 Gray-Box тестування та Chrome DevTools](#-gray-box-тестування-та-chrome-devtools)
8. [🧩 Матриця простежуваності (RTM & Test Design)](#-матриця-простежуваності-rtm--test-design)
9. [🔑 Тестові дані (Test Data Management)](#-тестові-дані-test-data-management)
10. [🐛 Звіти про дефекти (Bug Reports)](#-звіти-про-дефекти-bug-reports)
11. [🚦 Оцінка якості та рішення щодо релізу (Release Decision)](#-оцінка-якості-та-рішення-щодо-релізу-release-decision)
12. [📁 Структура репозиторію та артефакти](#-структура-репозиторію-та-артефакти)
13. [👤 Інформація про автора](#-інформація-про-автора)

---

## 📌 Огляд проєкту (Project Overview)

Даний репозиторій представляє комплексний практичний проєкт із **ручного (Manual) та Gray-Box тестування** вітрини інтернет-магазину на базі платформи Shopify: **[Sauce Demo Store](https://sauce-demo.myshopify.com/)**.

### 🎯 Головна мета:
Забезпечення стабільності, коректності бізнес-логіки та якості взаємодії користувача з платформою електронної комерції згідно зі стандартами **ISTQB**. 

Тестування охоплює не лише перевірку графічного інтерфейсу (UI), а й глибоку **Gray-Box діагностику** клієнт-серверної взаємодії за допомогою **Chrome DevTools** (контроль HTTP-запитів, статус-кодів, REST/AJAX payload у вкладці **Network**, логування помилок у **Console**, перевірка cookie-сесій та токенів у **Application**).

> 🔗 **Швидкі посилання:**
> * 📊 [Онлайн-документація в Google Sheets](https://docs.google.com/spreadsheets/d/1zap12LKoAyAgU-BIlhZ0P4baVU2k3ds_g0f-1FYcWCQ/edit?usp=sharing)
> * 🌐 [Тестоване веб-середовище (Sauce Demo)](https://sauce-demo.myshopify.com/)
> * 🐞 [Jira Cloud Workspace](https://viktoriayarmolenko17.atlassian.net/)

---

## 🔄 Процес тестування (STLC Workflow)

Проєкт виконано за повним циклом тестування програмного забезпечення (**Software Testing Life Cycle — STLC**):

```mermaid
flowchart LR
    A["1. Аналіз вимог<br/>(Scope & Specs)"] --> B["2. Test Strategy<br/>& Test Plan"]
    B --> C["3. Тест-дизайн<br/>(42 TCs + RTM)"]
    C --> D["4. Підготовка оточення<br/>& Тестових даних"]
    D --> E["5. Виконання тестів<br/>(UI + Gray-Box DevTools)"]
    E --> F["6. Баг-трекінг<br/>(Jira KAN-14, KAN-15)"]
    F --> G["7. Test Summary Report<br/>& Quality Gate"]
```

---

## 🎯 Обсяг тестування (Testing Scope)

### ✅ Входить в обсяг (In-Scope)
1. **Аутентифікація та особистий кабінет:** вхід користувача (`/account/login`), реєстрація нових акаунтів (`/account/register`), відновлення пароля (`/account/recover`), вихід із системи (`Logout`), перегляд даних профілю.
2. **Каталог товарів та навігація:** відображення каталогу (`/collections/all`), сітка товарів, пагінація сторінок, категорійне меню, сортування за ціною та алфавітом.
3. **Картка товару (Product Details Page — PDP):** галерея фотографій, вибір комбінацій параметрів (розмір, колір), опис, ціна, перевірка кнопки *Add to Cart*.
4. **Кошик (Cart Drawer & Cart Page):** висувна панель (Drawer), зміна кількості одиниць, видалення товарів, динамічний перерахунок Subtotal, збереження стану кошика в сесії після перезавантаження.
5. **Оформлення замовлення (Checkout Flow):** перехід до чекауту, введення контактної інформації та адреси доставки, перевірка обов'язкових полів (до етапу введення платіжних даних).
6. **Пошук та фільтрація:** пошук за ключовими словами, обробка порожнього стану (Zero Results State), стійкість до спеціальних символів.
7. **Адаптивність UI (Responsive Testing):** крос-девайсна перевірка на роздільних здатностях Mobile (375px), Tablet (768px), Desktop (1440px+), перевірка роботи гамбургер-меню.
8. **Gray-Box & Storefront AJAX API:** валідація ендпоінтів вітрини (`GET /products.json`, `GET /products/{handle}.js`, `GET /cart.js`, `POST /cart/add.js`, `POST /cart/change.js`).

### ❌ Поза обсягом (Out-of-Scope)
* Проведення реальних платіжних транзакцій через банківські картки (Stripe / Shopify Payments).
* Навантажувальне та стрес-тестування (Load/Stress Testing) на інфраструктуру Shopify.
* Тестування безпеки на рівні серверної інфраструктури SaaS.
* Прямі SQL-запити до бази даних (обмежено архітектурою SaaS-платформи Shopify).
* Автоматизація UI/API (поточна фаза зосереджена на глибокому ручному та дослідницькому тестуванні).

---

## 🛠️ Стек та інструменти (Tools & Environment)

| Категорія | Інструмент / Технологія | Призначення в проєкті |
| :--- | :--- | :--- |
| **Test Management** | **Google Sheets / MS Excel** | Ведення Test Strategy, Test Plan, Test Suites, Test Cases, RTM, Test Data та Test Summary Report з динамічними формулами (`COUNTIF`, `COUNTA`) |
| **Gray-Box Testing** | **Chrome DevTools** | Аналіз HTTP-запитів/відповідей (Network), інспектування DOM-дерева (Elements), перехоплення JavaScript-помилок (Console), аналіз Cookies та LocalStorage (Application) |
| **Bug Tracking** | **Jira Software (Cloud)** | Документування знайдених дефектів, фіксація кроків відтворення, пріоритетів (Severity/Priority), лінкування з тест-кейсами |
| **API Testing** | **Storefront AJAX / cURL** | Пряма валідація JSON-відповідей, перевірка статус-кодів (200 OK, 302 Found, 400 Bad Request, 404 Not Found) |
| **Тестова ОС** | **Linux (Kubuntu 24.04 LTS)** | Робоча станція QA інженера |
| **Браузери** | **Google Chrome (v152.0.7977.64), Chromium, Vivaldi** | Кросбраузерне та адаптивне тестування |

---

## 📊 Ключові метрики тестування (Test Metrics)

Підсумкові результати циклу тестування з вкладки **Test Summary Report**:

| Метрика | Значення | Статус / Інтерпретація |
| :--- | :---: | :--- |
| **Всього тест-сьютів (Test Suites)** | **9** | Покривають усі ключові функціональні модулі платформи |
| **Заплановано та виконано тест-кейсів** | **42** | **100% виконання** запланованого обсягу робіт |
| **Успішно пройдено (Passed)** | **39** | Основні користувацькі сценарії функціонують стабільно |
| **Провалено (Failed)** | **3** | Локалізовано дефекти сортування каталогу та висувного кошика |
| **Рівень успішності (Pass Rate)** | **92.86%** | Відповідає високому рівню базової стабільності системи |
| **Зареєстровано багів у Jira** | **2** | 1 Major (P2), 1 Minor (P3), **0 Blocker / 0 Critical** |
| **Кількість вимог (Requirements)** | **42** | Всі вимоги зафіксовані в системі вимог |
| **Покриття вимог тестами (RTM Coverage)** | **100%** | Повна двостороння простежуваність (Requirement ↔ TC ↔ Bug) |

```
Загальний статус виконання (42 тест-кейси):
███████████████████████████████████████░░░  39 Passed (92.86%) / 3 Failed (7.14%)
```

---

## 📂 Розподіл тест-сьютів (Test Suites Breakdown)

Деталізація виконання за тестовими наборами (**Test Suites**):

| Suite ID | Модуль / Функціонал | Опис перевірок | К-сть ТК | Пріоритет | Статус |
| :---: | :--- | :--- | :---: | :---: | :---: |
| **TS_01** | **Authentication & Account** | Реєстрація, валідація форми, вхід, відновлення пароля, логаут, стан сесії | **16** | P1 | `PASSED (16/16)` |
| **TS_02** | **Product Catalog & Navigation** | Відображення сітки, меню, пагінація, сортування за ціною та алфавітом | **3** | P1 | `FAILED (1/3)` *(BUG_01)* |
| **TS_03** | **Product Details Page (PDP)** | Галерея зображень, перемикач варіантів, ціна, кнопка «Add to Cart» | **3** | P2 | `PASSED (3/3)` |
| **TS_04** | **Shopping Cart & Drawer** | Відкриття Drawer, зміна кількості, видалення, збереження сесії | **5** | P1 | `FAILED (4/5)` *(BUG_02)* |
| **TS_05** | **Checkout & Payment Flow** | Перехід до Checkout, валідація полів контактів та адреси доставки | **3** | P1 | `PASSED (3/3)` |
| **TS_06** | **Search & Filtering** | Пошук за ключовими словами, обробка відсутності результатів | **2** | P2 | `PASSED (2/2)` |
| **TS_07** | **Responsive UI Testing** | Мобільний інтерфейс (375px), планшет (768px), робота гамбургер-меню | **3** | P2 | `PASSED (3/3)` |
| **TS_08** | **API: Catalog & Product** | Публічні ендпоінти: `GET /products.json`, `GET /products/{handle}.js`, 404 | **3** | P1 | `PASSED (3/3)` |
| **TS_09** | **API: Cart (AJAX Cart API)** | Ендпоінти кошика: `GET /cart.js`, `POST /cart/add.js`, `/cart/change.js` | **4** | P1 | `PASSED (4/4)` |
| **РАЗОМ** | **9 сьютів** | **Комплексне наскрізне тестування** | **42** | **P1 / P2** | **42 виконано** |

---

## 🔍 Gray-Box тестування та Chrome DevTools

Під час тестування застосовувався підхід **Gray-Box**, що дозволило перевіряти систему на стику фронтенду та бекенду:

### 1. Вкладка Network (Мережева взаємодія):
* **Автентифікація Shopify:** форми надсилають `POST /account` або `POST /account/login`. При помилці сервер повертає `302 Found` (Redirect) назад на сторінку входу/реєстрації з подальшим `200 OK` та виведенням валідаційного повідомлення.
* **Клієнтська валідація:** при вводі невалідного email (без символу `@`) спрацьовує HTML5-валідація форми браузером — у Network надсилання запитів блокується (0 запитів на сервер).
* **AJAX Storefront API:**
  * `GET /products.json` — перевірено коректність структури JSON, наявність масиву `products`, відповідність полів `id`, `title`, `variants`.
  * `POST /cart/add.js` — повертає `200 OK` з оновленим об'єктом товару; при некоректних даних — `400 Bad Request`.
  * `GET /products/non-existing-product.js` — коректно повертає `404 Not Found`.

### 2. Вкладка Console (Логування помилок):
* Моніторинг JS-помилок у runtime. Саме тут було перехоплено критичний виняток **BUG_02**:
  ```javascript
  Uncaught TypeError: Cannot read properties of null (reading 'description')
      at Shopify.onCartUpdate (jquery.theme.js:648)
  ```

### 3. Вкладка Application (Сесії та пам'ять):
* Контроль збереження сесійних Cookies (`cart`, `_shopify_s`, `_shopify_y`).
* Перевірка персистентності стану кошика після жорсткого оновлення сторінки (`Ctrl + F5`) та повторного відкриття вкладки.

---

## 🧩 Матриця простежуваності (RTM & Test Design)

Для забезпечення 100% тестового покриття було розроблено **Requirements Traceability Matrix (RTM)**:
* **Зафіксовано вимог:** 42 бізнес- та технічні вимоги.
* **Покрито вимог:** 42 вимоги (**100% Coverage**).
* **Тип простежуваності:** Двостороння (Bi-directional Traceability: Вимога ↔ Тест-кейс ↔ Звіт про дефект у Jira).

### Використані техніки тест-дизайну:
* **Equivalence Partitioning (Еквівалентний поділ):** розбиття вхідних даних полів email та пароля на класи еквівалентності (валідні домени, відсутність `@`, відсутність доменної частини, незареєстровані користувачі).
* **Boundary Value Analysis (Аналіз граничних значень):** перевірка мінімальної довжини пароля на формі реєстрації (границя 5 символів: 4 символи — відхилення `TOO_SHORT`, 5 символів — успіх).
* **Use Case Testing (Тестування варіантів використання):** наскрізні сценарії купівлі (Happy Path: реєстрація → вибір товару на PDP → додавання в кошик → перехід до Checkout).
* **State Transition Testing (Тестування переходів станів):** зміна стану користувача (Guest → Authenticated → Session Expired/Logout).

---

## 🔑 Тестові дані (Test Data Management)

У вкладці **Test_Data_Auth** систематизовано тестові матриці для перевірки авторизації та реєстрації:

| Scenario ID | Feature | Вхідні дані (Email / Password) | Очікуваний результат | Рівень валідації |
| :---: | :--- | :--- | :--- | :--- |
| `REG_01` | Registration | `qa.testing+reg01@gmail.com` / `<valid>` | Акаунт успішно створено, надіслано лист | Backend / Database |
| `REG_02` | Registration | `qa.testing+user01@gmail.com` / `<valid>` | Помилка: *Email вже зареєстрований* | Backend (Duplicate check) |
| `REG_03` | Registration | `qa.testing+nodomain@` / `<valid>` | Серверний редирект 302, помилка *Email is invalid* | Backend Validation |
| `REG_04` | Registration | `qa.testingnogmail.com` / `<valid>` | Браузер блокує форму, запит у Network відсутній | Client-side (HTML5) |
| `REG_05` | Registration | `qa.testing.nopassword@gmail.com` / `<empty>` | Помилка поля пароля (*BLANK*) | Backend Validation |
| `REG_06` | Registration | `qa.testing+short@gmail.com` / `1234` (<5) | Помилка: *Password is too short (min 5 chars)* | BVA / Backend (302) |
| `LOG_01` | Login | `qa.testing+reg01@gmail.com` / `<valid>` | Редирект в `/account` (200 OK), збереження сесії | Happy Path Auth |
| `LOG_02` | Login | `testing+user01@gmail.com` / `<wrong>` | Помилка: *Incorrect email or password* | Negative Security |
| `LOG_03` | Login | `qa.testing+notregistred@...` / `<valid>` | Помилка: *Incorrect email or password* | Negative Security |
| `PWD_01` | Password Reset | `qa.testing+reg01@gmail.com` | Лист для відновлення надіслано на пошту | Account Recovery |
| `PWD_02` | Password Reset | `nonexistent.user.999@gmail.com` | Безпечне уніфіковане повідомлення | Security Best Practice |

---

## 🐛 Звіти про дефекти (Bug Reports)

У ході тестування було локалізовано та оформлено 2 дефекти в трекері **Jira Cloud**:

### 🔴 BUG_02: Кошик зависає на завантаженні після додавання товару; помилка `TypeError` у `jquery.theme.js`
* **Jira Key:** [KAN-15](https://viktoriayarmolenko17.atlassian.net/browse/KAN-15)
* **Пов'язаний тест-кейс:** `TC_CART_01`
* **Severity:** `Major` | **Priority:** `P2`
* **Середовище:** OS: Linux Kubuntu, Chrome Desktop (v152.0.7977.64), Shopify Theme (Sauce)
* **URL:** `https://sauce-demo.myshopify.com/collections/all`
* **Кроки для відтворення:**
  1. Відкрити сторінку каталогу товарів `/collections/all`.
  2. Додати будь-який товар у кошик кнопкою «Add to Cart».
  3. Відкрити бічний кошик (Cart Drawer).
* **Очікуваний результат:** Кошик плавно відкривається, товар відображається у списку, Subtotal підраховано коректно.
* **Фактичний результат:** Бічний кошик відкривається, але блокується нескінченним індикатором завантаження. У DevTools Console зафіксовано помилку:
  ```text
  Uncaught TypeError: Cannot read properties of null (reading 'description')
      at Shopify.onCartUpdate (jquery.theme.js:648)
  ```
* **Аналіз причини (Root Cause):** У файлі `jquery.theme.js` на рядку 648 функція `onCartUpdate` намагається звернутися до властивості `description` об'єкта товару, коли той повертається як `null`. Відсутня перевірка на `null/undefined` (null-check).

---

### 🟡 BUG_01: На сторінці каталогу відсутній UI-елемент сортування товарів
* **Jira Key:** [KAN-14](https://viktoriayarmolenko17.atlassian.net/browse/KAN-14)
* **Пов'язані тест-кейси:** `TC_CAT_02`, `TC_CAT_03`
* **Severity:** `Minor` | **Priority:** `P3`
* **Середовище:** OS: Linux Kubuntu, Chrome Desktop (v152.0.7977.64), Shopify Theme (Sauce)
* **URL:** `https://sauce-demo.myshopify.com/collections/all`
* **Кроки для відтворення:**
  1. Відкрити головну сторінку каталогу `/collections/all`.
  2. Знайти інтерфейсний елемент (dropdown-селектор) сортування товарів за ціною або алфавітом.
* **Очікуваний результат:** Вгорі сітки каталогу відображається випадаючий список «Sort by» (Price: Low to High, High to Low, A-Z, Z-A).
* **Фактичний результат:** Елемент керування сортуванням відсутній у розмітці UI. При цьому ручна передача параметрів в URL (наприклад, `?sort_by=price-ascending` або `?sort_by=title-ascending`) успішно повертає відсортовані сервером товари.
* **Аналіз причини (Root Cause):** Функціональність бекенд-сортування повністю підтримується платформою Shopify, проте у Liquid-шаблоні вітрини випадаючий селектор не включений до верстки сторінки колекції.

---

## 🚦 Оцінка якості та рішення щодо релізу (Release Decision)

> ### ⚠️ Фінальний статус: **CONDITIONAL PASS (Умовно схвалено)**
> **Quality Gate:** Реліз на Production заблоковано до усунення дефекту **BUG_02 (KAN-15)**.
> Зависання кошика безпосередньо впливає на головну конверсійну воронку e-commerce платформи та блокує оформлення замовлень для частини користувачів.

### Рекомендований план дій:
1. **Розробка (Development):**
   * **Хотфікс BUG_02:** додати перевірку на `null` (`if (item && item.description)`) у функції `Shopify.onCartUpdate` (`jquery.theme.js:648`).
   * **Доопрацювання BUG_01:** вивести випадаючий список вибору сортування в Liquid-шаблоні колекцій каталогу.
2. **QA інженерія:**
   * Провести повторне тестування (Re-testing) виправленого кошика.
   * Виконати регресійне тестування (Regression Suite: TS_04, TS_05, TS_09).
3. **Product Owner:**
   * Дозволити випуск хотфіксу на Staging із наступним повторним тестуванням перед відкриттям релізу на Production.

---

## 📁 Структура репозиторію та артефакти

```text
saucedemo-qa/
├── README.md                        # Головна презентація та огляд проєкту на GitHub
└── SauceDemo_QA_Documentation.xlsx  # Комплексний Excel-файл з усіма вкладками
```

### 📑 Структура вкладок робочого файлу документації:
1. **`Test Strategy`** — цілі, межі тестування (In/Out-of-Scope), типи тестування, критерії входу/виходу, оцінка ризиків.
2. **`Test Plan`** — календарний графік завдань (Day 1 - Day 9), ролі та статус виконання.
3. **`Test Suites`** — структура 9 тест-сьютів із динамічним підрахунком кількості тест-кейсів.
4. **`Test Cases`** — 42 детальних атомарних тест-кейси з передумовами, кроками, очікуваними даними UI та DevTools Network.
5. **`RTM`** — матриця простежуваності 42 вимог до тест-кейсів та Jira-задач (100% покриття).
6. **`Bug Reports`** — детальні звіти про баги з кроками відтворення, фактичними результатами та стектрейсами.
7. **`Test_Data_Auth`** — матриця тестових даних для реєстрації та авторизації з описом клієнтської та серверної валідації.
8. **`Test Summary Report`** — виконавчий звіт із підсумковими метриками, аналізом якості та рекомендаціями.

---

## 👤 Інформація про автора

* **Автор:** QA Manual / Gray-Box Test Engineer
* **Контакти:** [viktoria.yarmolenko17@gmail.com](mailto:viktoria.yarmolenko17@gmail.com)
* **Jira Workspace:** [viktoriayarmolenko17.atlassian.net](https://viktoriayarmolenko17.atlassian.net/)
* **Ключові компетенції:** Web Testing, E-commerce, Chrome DevTools (Network, Console, Application), Storefront REST/AJAX API, ISTQB Test Design Techniques (EP, BVA, Use Case, State Transition), Test Documentation (Test Plan, Test Strategy, RTM, Test Summary Report), Jira Bug Tracking.
