# Урок 01. Вступ у TypeScript: навіщо, налаштування, базові типи

> **Модуль 2. TypeScript та Основи React** · Аудиторно: 2 год · Самостійно: 4 год

## 🎯 Мета уроку

Зрозуміти, яку проблему розв'язує TypeScript, налаштувати перший TS-проєкт з нуля та навчитися описувати базові типи даних, щоб помилки ловилися ще до запуску коду.

**Після уроку студент зможе:**

- пояснити різницю між JavaScript і TypeScript та навіщо компанії переходять на TS;
- встановити TypeScript, створити `tsconfig.json` і скомпілювати `.ts` у `.js` командою `tsc`;
- використовувати базові типи: `string`, `number`, `boolean`, `null`, `undefined`, масиви, tuples;
- вирішувати, де писати type annotation, а де покластися на type inference;
- пояснити різницю між `any` та `unknown` і безпечно працювати з `unknown`;
- перевіряти ідеї швидко в TypeScript Playground.

## 📋 Передумови

- Впевнене знання JavaScript з Модуля 1: змінні, типи даних, функції, масиви, об'єкти, `async/await`.
- Встановлені Node.js LTS (перевірка: `node -v`) та VS Code.
- Вміння працювати в терміналі та з Git/GitHub (створити репозиторій, зробити commit, push).

## ⏱ План заняття (для викладача)

| Час | Етап | Що робимо |
|---|---|---|
| 0:00–0:10 | Мотивація | Показуємо JS-баг, який TS ловить одразу (`user.nmae`, `"5" + 3`) |
| 0:10–0:25 | Теорія | Що таке TypeScript, як працює компіляція, Playground |
| 0:25–0:45 | Live coding | `npm init`, встановлення TS, `tsconfig.json`, `strict`, перший `tsc` |
| 0:45–1:10 | Теорія + приклади | Базові типи, annotations vs inference, масиви, tuples |
| 1:10–1:25 | Теорія | `any` vs `unknown`, `null`/`undefined` у strict-режимі |
| 1:25–1:55 | Практика в класі | Завдання 1–3 |
| 1:55–2:00 | Підсумок | Питання, пояснення домашнього завдання |

## 📖 Теорія

### Що таке TypeScript і навіщо він потрібен

JavaScript — **динамічно типізована** мова: тип змінної з'ясовується лише під час виконання. Це зручно для маленьких скриптів, але у великому застосунку помилки виявляються занадто пізно — у браузері користувача.

```js
// Звичайний JavaScript — жодних попереджень у редакторі
const user = { name: "Олена", age: 21 };

console.log(user.nmae);       // undefined — одруківка, але JS мовчить
console.log(user.age + "1");  // "211" — замість 22
user.greet();                 // TypeError: user.greet is not a function (лише під час запуску!)
```

**TypeScript (TS)** — це JavaScript + **статичні типи**. Ви описуєте, якої «форми» мають бути дані, і спеціальна програма — **компілятор** `tsc` — перевіряє код **ще до запуску**.

```ts
const user = { name: "Олена", age: 21 };

console.log(user.nmae);
// ❌ Error: Property 'nmae' does not exist on type '{ name: string; age: number; }'.
//    Did you mean 'name'?
```

> 💡 **Аналогія.** JavaScript — як відправити посилку без перевірки адреси: дізнаєшся про помилку, коли посилка повернеться. TypeScript — як поштовий працівник, що одразу каже: «У вас у назві вулиці одруківка».

Ключові факти:

| Факт | Пояснення |
|---|---|
| TS — **надмножина** (superset) JS | Будь-який валідний JS — це валідний TS (хоча TS може показати помилки типів) |
| Браузер **не розуміє** TS | Код компілюється (точніше — *транспілюється*) у звичайний JS |
| Типи **зникають** після компіляції | Під час виконання програми їх немає — вони лише для перевірки |
| Перевага — у редакторі | Автодоповнення, підказки, безпечний рефакторинг у VS Code |

Чому це важливо для стажування: більшість сучасних React- і React Native-проєктів пишуть на TypeScript. Без нього ви не прочитаєте код команди.

### Як працює компіляція

```
 index.ts  ──►  tsc (перевірка типів + видалення типів)  ──►  index.js  ──►  node / браузер
```

```ts
// index.ts (до компіляції)
function add(a: number, b: number): number {
  return a + b;
}
```

```js
// index.js (після компіляції) — типи просто видалені
function add(a, b) {
  return a + b;
}
```

### TypeScript Playground

Найшвидший спосіб спробувати TS без встановлення — **[TypeScript Playground](https://www.typescriptlang.org/play)**:

- ліворуч пишете TS, праворуч бачите згенерований JS (вкладка `.JS`);
- помилки підкреслюються червоним, а наведення курсора показує тип;
- вкладка **TS Config** дозволяє вмикати/вимикати `strict` та інші опції;
- кнопка **Share** дає посилання — зручно надсилати код викладачу або в Pull Request.

> 💡 Використовуйте Playground для швидких експериментів: «а що буде, якщо…?». Для проєктів — локальне встановлення.

### Встановлення TypeScript у проєкт

TypeScript встановлюють **локально в кожен проєкт** як dev-залежність (`-D`) — так у всієї команди буде однакова версія.

```bash
mkdir ts-intro && cd ts-intro
npm init -y                  # створює package.json
npm pkg set type=module      # кажемо Node, що наш код — ES modules
npm install -D typescript    # встановлюємо компілятор
npx tsc -v                   # перевірка: Version 5.x / 6.x (або новіша)
```

`npx` запускає програму з локального `node_modules/.bin`, тож глобально нічого ставити не треба.

### `tsconfig.json` — налаштування компілятора

Команда `npx tsc --init` створює файл з багатьма коментарями. Для навчання зручніше написати короткий і зрозумілий конфіг самостійно. Створіть у корені проєкту `tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "rootDir": "src",
    "outDir": "dist",
    "strict": true,
    "noEmitOnError": true,
    "moduleDetection": "force",
    "skipLibCheck": true
  },
  "include": ["src"]
}
```

| Опція | Що означає |
|---|---|
| `target` | У яку версію JS компілювати (`ES2022` — сучасний синтаксис залишається як є) |
| `module` | Формат модулів; `NodeNext` — як у сучасному Node.js |
| `rootDir` / `outDir` | Звідки брати `.ts` і куди класти готові `.js` |
| `strict` | **Найважливіша опція** — вмикає всі суворі перевірки |
| `noEmitOnError` | Не створювати `.js`, якщо є помилки типів |
| `moduleDetection: "force"` | Кожен файл — окремий модуль (змінні з різних файлів не конфліктують) |
| `skipLibCheck` | Не перевіряти типи всередині бібліотек — швидше компіляція |
| `include` | Які папки компілювати |

#### Що вмикає `strict: true`

`strict` — це «пакет» з кількох перевірок. Найважливіші для початківця:

- **`noImplicitAny`** — заборонено параметри без типу, якщо TS не може його вивести;
- **`strictNullChecks`** — `null` і `undefined` не можна «тихо» підставити замість рядка чи числа.

```ts
// Без strict — TS мовчить, а з strict:
function double(x) {
  // ❌ Error: Parameter 'x' implicitly has an 'any' type.
  return x * 2;
}

let title: string = null;
// ❌ Error: Type 'null' is not assignable to type 'string'.
```

> ⚠️ **Завжди вмикайте `strict: true`.** Без нього TypeScript пропускає більшість реальних помилок, і ви отримуєте «JavaScript з зайвими двокрапками». У всіх сучасних шаблонах (зокрема Vite, з яким працюватимемо з уроку 05) суворий режим увімкнено.

### Перша компіляція

Створіть `src/index.ts`:

```ts
const userName: string = "Олена";

function greet(name: string): string {
  return `Привіт, ${name}!`;
}

console.log(greet(userName)); // Привіт, Олена!
```

Компілюємо та запускаємо:

```bash
npx tsc            # перевіряє типи і створює dist/index.js
node dist/index.js # Привіт, Олена!
npx tsc --watch    # режим спостереження: перекомпілює при кожному збереженні
```

Додайте скрипти в `package.json`, щоб не пам'ятати команди:

```json
"scripts": {
  "build": "tsc",
  "dev": "tsc --watch",
  "start": "node dist/index.js"
}
```

> 💡 Сучасні версії Node.js (22.18+, 24 LTS) вміють запускати `.ts` напряму: `node src/index.ts` — вони просто *видаляють* типи, але **не перевіряють** їх. Тому `tsc` (або редактор) все одно потрібен для перевірки.

> 💡 Додайте `dist/` і `node_modules/` у `.gitignore` — згенерований код і залежності не комітять.

### Базові (примітивні) типи

| Тип | Приклади значень |
|---|---|
| `string` | `"Київ"`, `'abc'`, `` `Привіт, ${name}` `` |
| `number` | `42`, `3.14`, `-1`, `NaN`, `Infinity` |
| `boolean` | `true`, `false` |
| `null` | `null` |
| `undefined` | `undefined` |
| `bigint`, `symbol` | рідко потрібні на старті |

```ts
let city: string = "Львів";
let temperature: number = 18.5;
let isRaining: boolean = false;

city = "Одеса";   // ✅ OK — рядок у рядок
city = 42;        // ❌ Error: Type 'number' is not assignable to type 'string'.
```

> ⚠️ Типи пишуться **з малої літери**: `string`, а не `String`. `String` з великої — це об'єкт-обгортка JS, його не використовують як тип.

### Type annotation vs type inference

**Type annotation** (анотація) — ви явно пишете тип через двокрапку: `let x: number = 5`.
**Type inference** (виведення типу) — TS сам визначає тип зі значення.

```ts
let count = 10;          // TS вивів тип: number
count = "десять";        // ❌ Error: Type 'string' is not assignable to type 'number'.

const appName = "Weather"; // тип: "Weather" (const не змінюється — тип є конкретним значенням)
let theme = "dark";        // тип: string (let може змінитися)
```

Наведіть курсор у VS Code на змінну — побачите виведений тип.

**Правило «золотої середини»:**

| Ситуація | Що робити |
|---|---|
| Змінна з одразу заданим значенням | Покладіться на inference: `const total = 0` |
| Параметри функцій | **Завжди** анотуйте: `function f(price: number)` |
| Значення функції, що повертається (return) | Можна вивести, але анотація робить намір явним |
| Змінна, оголошена без значення | Анотуйте: `let result: string;` |
| Порожній масив | Анотуйте: `const items: string[] = []` |

```ts
// ❌ Зайва анотація — шум
const price: number = 100;

// ✅ Достатньо так
const price2 = 100;

// ✅ Тут анотація потрібна — значення з'явиться пізніше
let message: string;
if (price2 > 50) {
  message = "Дорого";
} else {
  message = "Доступно";
}
console.log(message); // Дорого
```

### Масиви

Два рівнозначні записи — частіше використовують перший:

```ts
const tags: string[] = ["react", "typescript"];
const scores: Array<number> = [90, 85, 77];

tags.push("vite");  // ✅
tags.push(5);       // ❌ Error: Argument of type 'number' is not assignable to parameter of type 'string'.

const prices = [10, 20, 30];   // inference: number[]
const total = prices.reduce((sum, p) => sum + p, 0); // total: number
console.log(total); // 60

const mixed = [1, "two", 3];   // inference: (string | number)[]
```

Масив лише для читання — `readonly`:

```ts
const weekDays: readonly string[] = ["Пн", "Вт", "Ср"];
weekDays.push("Чт"); // ❌ Error: Property 'push' does not exist on type 'readonly string[]'.
```

### Tuples (кортежі)

**Tuple** — масив **фіксованої довжини**, де кожна позиція має свій тип. Аналогія: бланк з полями «Ім'я | Вік» — порядок і кількість полів відомі.

```ts
// координати на мапі: [широта, довгота]
const kyiv: [number, number] = [50.45, 30.52];

// пара «назва товару — ціна»
const product: [string, number] = ["Навушники", 1299];
const [productName, productPrice] = product; // деструктуризація
console.log(productName, productPrice); // Навушники 1299

const wrong: [string, number] = [1299, "Навушники"];
// ❌ Error: Type 'number' is not assignable to type 'string'.

// Позиції можна назвати — це підказки для читача
type RGB = [red: number, green: number, blue: number];
const white: RGB = [255, 255, 255];
```

> 💡 Tuples ви побачите в React: `const [count, setCount] = useState(0)` — `useState` повертає саме tuple з двох елементів.

### `any` vs `unknown`

**`any`** — «вимкнути перевірку типів». З `any` можна робити що завгодно — і TS нічого не помітить.

```ts
let data: any = "текст";
data.toFixed(2);    // TS мовчить, але під час запуску: TypeError!
data.foo.bar.baz;   // теж мовчить
```

**`unknown`** — «тип невідомий, спершу перевір». Це безпечна альтернатива `any`: використати значення можна лише після перевірки.

```ts
let input: unknown = JSON.parse('{"name":"Олена"}');

input.name;
// ❌ Error: 'input' is of type 'unknown'.

if (typeof input === "string") {
  console.log(input.toUpperCase()); // ✅ тут TS знає, що це string
}

if (typeof input === "object" && input !== null && "name" in input) {
  console.log(input.name); // ✅ Олена
}
```

| | `any` | `unknown` |
|---|---|---|
| Можна присвоїти будь-що | ✅ | ✅ |
| Можна викликати методи без перевірки | ✅ (небезпечно) | ❌ |
| Можна передати в змінну іншого типу | ✅ | ❌ (лише після перевірки) |
| Коли використовувати | Майже ніколи (міграція старого коду) | Дані ззовні: `JSON.parse`, API, `catch (error)` |

> ⚠️ Кожен `any` — це «дірка» в типобезпеці. У командах часто є правило лінтера, яке забороняє `any`. Якщо не знаєте тип — пишіть `unknown` і перевіряйте.

Перевірки на зразок `typeof` називаються **narrowing** (звуження типу) — детально розберемо в уроці 03.

### `null` та `undefined` у strict-режимі

Якщо значення може бути відсутнім, це треба явно вказати через `|` («або») — **union type** (детально в уроці 02):

```ts
let selectedCity: string | null = null; // ще не вибрано
selectedCity = "Харків";                // ✅

// Метод find може нічого не знайти → тип результату: string | undefined
const cities = ["Київ", "Львів"];
const found = cities.find((c) => c.startsWith("Д"));
console.log(found.length);
// ❌ Error: 'found' is possibly 'undefined'.
console.log(found?.length); // ✅ undefined — optional chaining з Модуля 1
```

Це одна з найкорисніших перевірок TS: вона ловить класичну помилку `Cannot read properties of undefined`.

## 🛠 Практика в класі

### Завдання 1. Перший TS-проєкт

1. Створіть папку `ts-intro`, виконайте `npm init -y`, `npm pkg set type=module`, `npm install -D typescript`.
2. Створіть `tsconfig.json` з розділу теорії.
3. Створіть `src/index.ts`, що виводить привітання та поточний рік.
4. Додайте скрипти `build` і `start`, запустіть `npm run build && npm start`.
5. Навмисно зробіть помилку типу (наприклад, `const year: number = "2026"`) і переконайтеся, що `dist/` не оновився.

**Очікуваний результат:** у терміналі `Привіт, <ім'я>! Зараз 2026 рік.`; з помилкою — повідомлення `error TS2322`.

<details><summary>Рішення</summary>

```ts
// src/index.ts
const studentName = "Олена";
const year: number = new Date().getFullYear();

function greet(name: string, currentYear: number): string {
  return `Привіт, ${name}! Зараз ${currentYear} рік.`;
}

console.log(greet(studentName, year));
```

```json
// фрагмент package.json
"scripts": {
  "build": "tsc",
  "start": "node dist/index.js"
}
```

</details>

### Завдання 2. Додайте типи до JS-коду

Перейменуйте файл у `src/cart.ts`, додайте анотації там, де вони потрібні (параметри, порожні масиви), і виправте помилки, які покаже TS.

```ts
// Стартовий код (зараз має помилки в strict-режимі)
const items = [];

function addItem(name, price) {
  items.push({ name, price });
}

function getTotal(discount) {
  let total = 0;
  for (const item of items) {
    total += item.price;
  }
  return total - total * discount;
}

addItem("Чашка", 150);
addItem("Футболка", "450"); // підозрілий рядок
console.log(getTotal(0.1));
```

**Очікуваний результат:** TS підсвічує `"450"`; після виправлення виводиться `540`.

<details><summary>Рішення</summary>

```ts
// Тип елемента описуємо прямо в масиві (в уроці 02 навчимося виносити його в interface)
const items: { name: string; price: number }[] = [];

function addItem(name: string, price: number): void {
  items.push({ name, price });
}

function getTotal(discount: number): number {
  let total = 0;
  for (const item of items) {
    total += item.price;
  }
  return total - total * discount;
}

addItem("Чашка", 150);
addItem("Футболка", 450); // виправили рядок на число
console.log(getTotal(0.1)); // 540
```

`void` означає «функція нічого не повертає» — детальніше в уроці 03.

</details>

### Завдання 3. Безпечний `unknown`

Напишіть функцію `formatTemperature(value: unknown): string`, яка:

- для числа повертає `"18.5°C"` (одна цифра після коми);
- для рядка, який можна перетворити на число, теж повертає `"…°C"`;
- в інших випадках — `"Немає даних"`.

```ts
console.log(formatTemperature(18.456)); // 18.5°C
console.log(formatTemperature("21"));   // 21.0°C
console.log(formatTemperature(null));   // Немає даних
console.log(formatTemperature("abc"));  // Немає даних
```

<details><summary>Рішення</summary>

```ts
function formatTemperature(value: unknown): string {
  if (typeof value === "number") {
    return `${value.toFixed(1)}°C`;
  }
  if (typeof value === "string") {
    const parsed = Number(value);
    if (!Number.isNaN(parsed) && value.trim() !== "") {
      return `${parsed.toFixed(1)}°C`;
    }
  }
  return "Немає даних";
}
```

</details>

## ❌ Типові помилки початківців

| Помилка | Чому це проблема | Як правильно |
|---|---|---|
| Відкривають `.ts` файл у браузері або `<script src="index.ts">` | Браузер не розуміє синтаксис типів | Компілювати через `tsc` (або Vite) і підключати `.js` |
| Вимикають `strict`, «бо забагато помилок» | Втрачається головна користь TS | Залишати `strict: true` і виправляти причину помилок |
| Пишуть `any` всюди | Перевірка типів фактично вимкнена | `unknown` + перевірка, або описати точний тип |
| Анотують кожну змінну: `const x: number = 5` | Зайвий шум, важче читати | Довіряти inference, анотувати параметри функцій |
| `String`, `Number`, `Boolean` з великої літери | Це типи об'єктів-обгорток, а не примітивів | `string`, `number`, `boolean` |
| `const list = []` без типу | Масив отримує незручний тип, помилки при `push` | `const list: string[] = []` |
| Думають, що типи перевіряються під час виконання | Після компіляції типів немає | Дані з API/форм перевіряти кодом (`typeof` тощо) |
| Комітять `dist/` та `node_modules/` | Згенеровані файли засмічують репозиторій | Додати їх у `.gitignore` |

## 🏠 Домашнє завдання (~4 год)

Створіть публічний репозиторій `ts-basics-homework` на GitHub. Кожне завдання — окремий файл у `src/`. Роботу здавайте через **Pull Request** з гілки `homework-01` у `main` (як у Модулі 1) і надішліть посилання на PR.

### 1. Базовий — «Профіль користувача» (≈1 год)

Файл `src/profile.ts`. Оголосіть змінні для профілю: ім'я, вік, email, чи підтверджено email, список хобі (`string[]`), координати міста (tuple `[number, number]`), дата останнього входу (`string | null`). Виведіть у консоль гарно відформатовану картку профілю. Використовуйте inference там, де можливо, і анотацію там, де потрібно.

### 2. Базовий — «Конвертер валют» (≈1 год)

Файл `src/currency.ts`. Функція `convert(amount: number, rate: number): number` і функція `formatMoney(amount: number, currency: string): string`, що повертає, наприклад, `"1 250.00 UAH"` (підказка: `toLocaleString("uk-UA", { minimumFractionDigits: 2 })`). Виведіть 3 приклади конвертації.

### 3. Середній — «Парсер налаштувань» (≈1 год)

Файл `src/settings.ts`. Функція `parseVolume(raw: unknown): number`, що приймає значення з «localStorage» (`unknown`) і повертає число від 0 до 100: число — обмежити діапазоном, рядок-число — перетворити, все інше — повернути `50`. Протестуйте на 6+ різних вхідних значеннях (число, рядок, `null`, `undefined`, `true`, `"abc"`, `150`).

### 4. ⭐ Просунутий — «Міграція з JS» (≈1 год)

Візьміть будь-який свій файл з домашніх завдань Модуля 1 (наприклад, роботу з масивами або об'єктами), скопіюйте його в `src/migrated.ts` і переведіть на TypeScript у strict-режимі **без жодного `any`**. У описі PR перелічіть 3+ помилки або потенційні баги, які знайшов TS.

**Вимоги до репозиторію:** `package.json` зі скриптами `build` і `start`, `tsconfig.json` зі `strict: true`, `.gitignore` з `node_modules` і `dist`, `npm run build` проходить без помилок.

### Критерії оцінювання

| Критерій | Бали |
|---|:---:|
| Репозиторій налаштований правильно (`tsconfig`, скрипти, `.gitignore`), здано через PR | 15 |
| Завдання 1: коректні типи, tuple, union з `null` | 20 |
| Завдання 2: функції з типізованими параметрами та return | 20 |
| Завдання 3: безпечна робота з `unknown`, всі кейси покриті | 20 |
| Завдання 4: міграція без `any`, опис знайдених проблем | 15 |
| Чистота коду: немає зайвих анотацій, зрозумілі назви, `npm run build` без помилок | 10 |
| **Разом** | **100** |

## ❓ Питання для самоперевірки

1. Чому браузер не може виконати `.ts` файл напряму?
2. Що відбувається з типами після компіляції?
3. Яку роль виконує опція `strict` і які дві перевірки з неї найважливіші?
4. Чим type annotation відрізняється від type inference? Наведіть приклад, коли анотація обов'язкова.
5. Чим tuple відрізняється від звичайного масиву?
6. Чому `unknown` безпечніший за `any`?
7. Який тип має `[1, 2, 3].find((n) => n > 5)` і чому?
8. Чому краще встановлювати TypeScript локально в проєкт, а не глобально?

<details><summary>Відповіді (для викладача)</summary>

1. Браузер виконує лише JavaScript; синтаксис типів (`: string`) для нього — синтаксична помилка. TS треба спершу скомпілювати в JS.
2. Вони повністю видаляються — у `.js` файлі типів немає, під час виконання вони не існують.
3. `strict` вмикає набір суворих перевірок. Найважливіші — `noImplicitAny` (не можна залишати параметри без типу) і `strictNullChecks` (`null`/`undefined` треба обробляти явно).
4. Annotation — тип пишемо вручну; inference — TS виводить тип зі значення. Анотація обов'язкова для параметрів функцій, змінних без початкового значення, порожніх масивів.
5. Tuple має фіксовану довжину, і кожна позиція має свій тип (`[string, number]`); масив — довільна довжина з елементами одного (або union) типу.
6. З `unknown` не можна нічого зробити без перевірки типу (narrowing), а `any` вимикає перевірки й дозволяє помилки під час виконання.
7. `number | undefined` — бо `find` може не знайти елемент.
8. Щоб у всіх учасників команди і в CI була однакова версія, зафіксована в `package.json`.

</details>

## 📚 Корисні ресурси

- [TypeScript Handbook — The Basics](https://www.typescriptlang.org/docs/handbook/2/basic-types.html)
- [TypeScript Handbook — Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html)
- [TypeScript Playground](https://www.typescriptlang.org/play)
- [TSConfig Reference — опис усіх опцій](https://www.typescriptlang.org/tsconfig)
- [TypeScript for JavaScript Programmers](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes.html)
- [MDN — JavaScript data types and data structures](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures)

**Наступний урок:** [02-interfaces-types.md](02-interfaces-types.md) — Interfaces, Types, union/intersection, literal types
