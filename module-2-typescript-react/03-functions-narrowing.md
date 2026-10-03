# Урок 03. Функції в TS, narrowing, type guards

> **Модуль 2. TypeScript та Основи React** · Аудиторно: 2 год · Самостійно: 4 год

## 🎯 Мета уроку

Навчитися повноцінно типізувати функції та безпечно працювати зі значеннями, що можуть мати кілька типів: звужувати union через перевірки, будувати discriminated unions і власні type guards.

**Після уроку студент зможе:**

- типізувати параметри, значення, що повертається, optional і default параметри;
- описувати тип функції (наприклад, для callback) і використовувати `void` та `never`;
- звужувати типи (narrowing) за допомогою `typeof`, `in`, `instanceof`, перевірок на `null`;
- моделювати стани (завантаження / успіх / помилка) через discriminated unions;
- писати власні type guards (`value is Type`);
- обирати між `as const` об'єктом і `enum`.

## 📋 Передумови

- Уроки 01–02: базові типи, `interface`/`type`, union та literal types.
- Функції, arrow functions, callbacks (Модуль 1, уроки 06, 07), `try/catch`, `async/await` (урок 16), класи на рівні розуміння `new Error()`.

## ⏱ План заняття (для викладача)

| Час | Етап | Що робимо |
|---|---|---|
| 0:00–0:10 | Розминка | Перевірка ДЗ; проблема: `function format(value: string \| number)` — як викликати `.toFixed()`? |
| 0:10–0:30 | Теорія | Типізація функцій: параметри, return, optional/default, function types, `void`/`never` |
| 0:30–0:55 | Теорія + live coding | Narrowing: `typeof`, truthiness, `in`, `instanceof`, `catch (error)` |
| 0:55–1:15 | Live coding | Discriminated union для стану завантаження, exhaustive check з `never` |
| 1:15–1:25 | Теорія | Custom type guards, `as const` vs `enum` |
| 1:25–1:55 | Практика в класі | Завдання 1–3 |
| 1:55–2:00 | Підсумок | Питання, пояснення ДЗ |

## 📖 Теорія

### Типізація параметрів і значення, що повертається

```ts
// параметри            значення, що повертається
function calcTotal(price: number, qty: number): number {
  return price * qty;
}

// Arrow function — тип return пишемо після дужок
const formatPrice = (amount: number): string => `${amount.toFixed(2)} грн`;

console.log(formatPrice(calcTotal(149.5, 2))); // 299.00 грн

calcTotal("100", 2);
// ❌ Error: Argument of type 'string' is not assignable to parameter of type 'number'.
calcTotal(100);
// ❌ Error: Expected 2 arguments, but got 1.
```

TS може вивести тип return сам, але явна анотація корисна: якщо ви випадково повернете не те, помилка буде **в функції**, а не там, де її викликають.

```ts
function getDiscount(isVip: boolean): number {
  if (isVip) {
    return 0.2;
  }
  // ❌ Error: Function lacks ending return statement and return type does not include 'undefined'.
}
```

### Optional і default параметри

```ts
// Optional (?) — параметр може бути не переданий, тип: string | undefined
function greet(name: string, greeting?: string): string {
  return `${greeting ?? "Привіт"}, ${name}!`;
}

console.log(greet("Олена"));           // Привіт, Олена!
console.log(greet("Олена", "Добрий день")); // Добрий день, Олена!

// Default — тип виводиться зі значення за замовчуванням (тут: number)
function paginate(items: string[], page = 1, perPage = 10): string[] {
  const start = (page - 1) * perPage;
  return items.slice(start, start + perPage);
}

console.log(paginate(["a", "b", "c", "d"], 2, 2)); // [ 'c', 'd' ]
```

> ⚠️ Optional параметри мають іти **після** обов'язкових: `function f(a?: string, b: number)` — помилка.

Об'єкт параметрів з деструктуризацією (дуже часто в React!):

```ts
interface SearchOptions {
  query: string;
  limit?: number;
  sort?: "asc" | "desc";
}

function search({ query, limit = 20, sort = "asc" }: SearchOptions): string {
  return `Шукаємо "${query}", ліміт ${limit}, сортування ${sort}`;
}

console.log(search({ query: "навушники" }));
// Шукаємо "навушники", ліміт 20, сортування asc
```

Rest-параметри:

```ts
function sum(...numbers: number[]): number {
  return numbers.reduce((acc, n) => acc + n, 0);
}
console.log(sum(1, 2, 3)); // 6
```

### Тип функції (function type)

Функції в JS — це значення, тому їх можна передавати як callback. Тип функції описують так: `(параметри) => тип_результату`.

```ts
type PriceFormatter = (amount: number) => string;

const uah: PriceFormatter = (amount) => `${amount} ₴`;   // типи параметрів виведуться
const usd: PriceFormatter = (amount) => `$${amount}`;

function printPrices(prices: number[], format: PriceFormatter): void {
  prices.forEach((p) => console.log(format(p)));
}

printPrices([100, 250], uah); // 100 ₴ / 250 ₴

// Тип callback можна писати і прямо в параметрі
function onButtonClick(handler: (clickCount: number) => void): void {
  handler(1);
}
```

У `interface` метод можна описати двома способами:

```ts
interface Cart {
  items: string[];
  add(item: string): void;          // метод
  clear: () => void;                // властивість-функція
}
```

### `void` і `never`

| Тип | Значення | Приклад |
|---|---|---|
| `void` | Функція **нічого корисного не повертає** | обробник кліку, `console.log` |
| `never` | Функція **ніколи не завершується нормально** | завжди кидає помилку, нескінченний цикл |

```ts
function logMessage(message: string): void {
  console.log(`[LOG] ${message}`);
}

function fail(message: string): never {
  throw new Error(message);
}

function getUserName(id: number): string {
  if (id <= 0) {
    fail("Некоректний id"); // TS знає: після цього рядка код не виконається
  }
  return `user-${id}`;
}
```

`never` також означає «неможливий тип» — нижче використаємо це для перевірки, що оброблено всі варіанти.

### Narrowing — звуження типу

**Narrowing** — TS аналізує ваші перевірки (`if`, `switch`, `return`) і всередині гілки знає точніший тип.

> 💡 **Аналогія.** Охоронець на вході: «Ви з квитком чи з бейджем?». Після перевірки він точно знає, куди вас пропустити. Так і TS після `if (typeof x === "string")` знає, що `x` — рядок.

#### `typeof` — для примітивів

```ts
function formatValue(value: string | number): string {
  if (typeof value === "number") {
    return value.toFixed(2);       // тут value: number
  }
  return value.trim();             // тут value: string (number вже відсіяли)
}

console.log(formatValue(3.14159)); // 3.14
console.log(formatValue("  hi ")); // hi
```

`typeof` повертає: `"string"`, `"number"`, `"boolean"`, `"undefined"`, `"object"`, `"function"`, `"bigint"`, `"symbol"`.

> ⚠️ `typeof null === "object"` — стара особливість JS. Тому для об'єктів додатково перевіряйте `!== null`.

#### Перевірка на `null` / `undefined` (truthiness і рівність)

```ts
function getInitials(name: string | null | undefined): string {
  if (!name) {
    return "??";                     // null, undefined або ""
  }
  return name                        // тут name: string
    .split(" ")
    .map((part) => part[0])
    .join("")
    .toUpperCase();
}

console.log(getInitials("Олена Петренко")); // ОП
console.log(getInitials(null));             // ??
```

> ⚠️ Truthiness-перевірка `if (!value)` відсіює також `0` і `""`. Для чисел краще `if (value === undefined)` або `value ?? 0`.

#### `in` — чи є властивість в об'єкті

```ts
interface Cat { meow(): void }
interface Dog { bark(): void }

function speak(pet: Cat | Dog): void {
  if ("meow" in pet) {
    pet.meow();   // pet: Cat
  } else {
    pet.bark();   // pet: Dog
  }
}

speak({ bark: () => console.log("Гав!") }); // Гав!
```

#### `instanceof` — для класів

Найчастіше — при обробці помилок. У `catch` помилка має тип `unknown` (в strict-режимі), бо кинути можна що завгодно:

```ts
try {
  JSON.parse("{ broken json");
} catch (error) {
  // error: unknown
  if (error instanceof Error) {
    console.log("Помилка:", error.message); // error: Error
  } else {
    console.log("Невідома помилка", error);
  }
}

function formatDate(input: Date | string): string {
  if (input instanceof Date) {
    return input.toLocaleDateString("uk-UA");   // input: Date
  }
  return new Date(input).toLocaleDateString("uk-UA");
}
```

#### Підсумкова таблиця

| Перевірка | Для чого | Приклад |
|---|---|---|
| `typeof x === "string"` | примітиви | `string \| number` |
| `if (x)`, `x !== null`, `x === undefined` | відсутні значення | `string \| null` |
| `"key" in obj` | об'єкти з різними полями | `Cat \| Dog` |
| `x instanceof Class` | екземпляри класів | `Error`, `Date` |
| `x.kind === "..."` | discriminated unions | див. нижче |

### Discriminated unions — найкорисніший патерн

Уявіть стан завантаження даних з API. Наївний варіант:

```ts
// ❌ Погано: можливі безглузді комбінації
interface BadState {
  isLoading: boolean;
  data?: string[];
  error?: string;
}
// { isLoading: true, data: [...], error: "..." } — і завантаження, і дані, і помилка одночасно?!
```

**Discriminated union** — union об'єктів, у кожного з яких є спільне поле-«мітка» (discriminant) з literal-типом:

```ts
type FetchState =
  | { status: "idle" }
  | { status: "loading" }
  | { status: "success"; data: string[] }
  | { status: "error"; message: string };

function renderState(state: FetchState): string {
  switch (state.status) {
    case "idle":
      return "Натисніть «Завантажити»";
    case "loading":
      return "Завантаження...";
    case "success":
      return `Отримано ${state.data.length} записів`; // тут TS знає про data
    case "error":
      return `Помилка: ${state.message}`;             // тут TS знає про message
  }
}

console.log(renderState({ status: "loading" }));                 // Завантаження...
console.log(renderState({ status: "success", data: ["a", "b"] })); // Отримано 2 записів
console.log(renderState({ status: "error", message: "404" }));    // Помилка: 404

const impossible: FetchState = { status: "loading", data: [] };
// ❌ Error: Object literal may only specify known properties, and 'data' does not exist in type '{ status: "loading"; }'.
```

Тепер «неможливі стани» неможливо навіть записати. Саме так ми будемо описувати стани в React-компонентах (уроки 07, 09).

#### Exhaustive check з `never`

Що, якщо колега додасть новий статус `"cancelled"`, а ви забудете його обробити? Додайте `default` з `never`:

```ts
function assertNever(value: never): never {
  throw new Error(`Необроблений варіант: ${JSON.stringify(value)}`);
}

function getStatusColor(state: FetchState): string {
  switch (state.status) {
    case "idle":
      return "gray";
    case "loading":
      return "blue";
    case "success":
      return "green";
    case "error":
      return "red";
    default:
      return assertNever(state); // якщо всі варіанти оброблено, тут state: never
  }
}
```

Якщо додати `| { status: "cancelled" }` у `FetchState`, рядок з `assertNever` одразу підсвітиться: `Argument of type '{ status: "cancelled"; }' is not assignable to parameter of type 'never'`. TS сам нагадає, що ви забули.

### Власні type guards (`value is Type`)

Іноді перевірка складна, і її хочеться винести в функцію. Але звичайна функція, що повертає `boolean`, **не** звужує тип. Потрібен **type predicate** — `value is Type`:

```ts
interface Product {
  id: number;
  title: string;
  price: number;
}

function isProduct(value: unknown): value is Product {
  return (
    typeof value === "object" &&
    value !== null &&
    "id" in value && typeof value.id === "number" &&
    "title" in value && typeof value.title === "string" &&
    "price" in value && typeof value.price === "number"
  );
}

const raw: unknown = JSON.parse('{"id":1,"title":"Чашка","price":150}');

if (isProduct(raw)) {
  console.log(raw.title.toUpperCase()); // ЧАШКА — тут raw: Product
}
```

Type guard + `filter` — класичне прибирання `null` з масиву:

```ts
const maybeNames: (string | null)[] = ["Олена", null, "Іван", null];

function isString(value: string | null): value is string {
  return value !== null;
}

const names = maybeNames.filter(isString); // names: string[]
console.log(names); // [ 'Олена', 'Іван' ]
```

> 💡 Починаючи з TypeScript 5.5, TS часто сам виводить type predicate для простих стрілочних функцій: `maybeNames.filter((n) => n !== null)` теж дає `string[]`.

> ⚠️ Type guard — це ваша **обіцянка**. Якщо всередині помилка в логіці (`return true`), TS повірить і пропустить неправильні дані.

### `as const` vs `enum`

Часто потрібен набір іменованих констант: ролі, статуси, категорії.

#### `enum` — конструкція TypeScript

```ts
enum OrderStatus {
  Pending = "PENDING",
  Paid = "PAID",
  Shipped = "SHIPPED",
}

const status: OrderStatus = OrderStatus.Paid;
console.log(status); // PAID
```

`enum` — одна з небагатьох речей у TS, яка **генерує JS-код** (об'єкт), а не просто зникає при компіляції.

#### `as const` — звичайний JS-об'єкт + literal types

```ts
const ORDER_STATUS = {
  Pending: "PENDING",
  Paid: "PAID",
  Shipped: "SHIPPED",
} as const; // усі поля стають readonly і literal-типами

// Отримуємо union значень: "PENDING" | "PAID" | "SHIPPED"
type OrderStatus = (typeof ORDER_STATUS)[keyof typeof ORDER_STATUS];

let current: OrderStatus = ORDER_STATUS.Paid; // ✅
current = "SHIPPED";                           // ✅ можна і просто рядком
current = "LOST";                              // ❌ Error

// Масив as const — зручно для списків варіантів
const THEMES = ["light", "dark", "system"] as const;
type Theme = (typeof THEMES)[number]; // "light" | "dark" | "system"
```

Конструкцію `keyof typeof` детально розберемо в уроці 04; поки що запам'ятайте патерн.

| | `enum` | `as const` + union |
|---|---|---|
| Це звичайний JavaScript | ❌ (особливий синтаксис TS) | ✅ |
| Можна передати просто рядок `"PAID"` | ❌ (для string enum) | ✅ |
| Працює з `erasableSyntaxOnly` / запуском `.ts` у Node | ❌ | ✅ |
| Можна перебрати значення | ✅ | ✅ (`Object.values`) |

> 💡 **Рекомендація для нових проєктів:** `as const` або просто `type Status = "a" | "b"`. Свіжий шаблон Vite (урок 05) вмикає опцію `erasableSyntaxOnly`, яка **забороняє** `enum`. Але `enum` часто трапляється в існуючому коді — його треба вміти читати.

## 🛠 Практика в класі

### Завдання 1. Утиліти для магазину

Напишіть з повною типізацією:

1. `applyDiscount(price: number, percent?: number): number` — без знижки повертає ціну як є.
2. `formatPrice(amount: number, currency = "UAH"): string` → `"1 250.00 UAH"`.
3. `type Validator = (value: string) => boolean` і функцію `validateAll(value: string, validators: Validator[]): boolean`.

```ts
console.log(applyDiscount(1000, 15)); // 850
console.log(formatPrice(1250));       // 1 250,00 UAH (формат залежить від локалі)
const notEmpty: Validator = (v) => v.trim().length > 0;
const isEmail: Validator = (v) => v.includes("@");
console.log(validateAll("olena@ex.com", [notEmpty, isEmail])); // true
console.log(validateAll("", [notEmpty, isEmail]));             // false
```

<details><summary>Рішення</summary>

```ts
function applyDiscount(price: number, percent?: number): number {
  if (percent === undefined) return price;
  return price - (price * percent) / 100;
}

function formatPrice(amount: number, currency = "UAH"): string {
  const formatted = amount.toLocaleString("uk-UA", {
    minimumFractionDigits: 2,
    maximumFractionDigits: 2,
  });
  return `${formatted} ${currency}`;
}

type Validator = (value: string) => boolean;

function validateAll(value: string, validators: Validator[]): boolean {
  return validators.every((validate) => validate(value));
}
```

</details>

### Завдання 2. Стан запиту до погодного API

Опишіть discriminated union `WeatherState` зі станами `idle`, `loading`, `success` (поля `city: string`, `temp: number`) і `error` (`message: string`). Напишіть `describeWeather(state: WeatherState): string` зі `switch` та exhaustive check через `never`. Потім додайте стан `"offline"` і переконайтеся, що TS показує помилку, доки ви його не обробите.

<details><summary>Рішення</summary>

```ts
type WeatherState =
  | { status: "idle" }
  | { status: "loading" }
  | { status: "success"; city: string; temp: number }
  | { status: "error"; message: string };

function assertNever(value: never): never {
  throw new Error(`Unhandled: ${JSON.stringify(value)}`);
}

function describeWeather(state: WeatherState): string {
  switch (state.status) {
    case "idle":
      return "Оберіть місто";
    case "loading":
      return "Завантажуємо погоду...";
    case "success":
      return `${state.city}: ${state.temp > 0 ? "+" : ""}${state.temp}°C`;
    case "error":
      return `Не вдалося: ${state.message}`;
    default:
      return assertNever(state);
  }
}

console.log(describeWeather({ status: "success", city: "Київ", temp: 14 })); // Київ: +14°C
```

</details>

### Завдання 3. Type guard для даних з API

Сервер повертає масив повідомлень, де частина записів «бита». Напишіть `interface Message { id: number; text: string; author: string }`, type guard `isMessage(value: unknown): value is Message` і відфільтруйте валідні записи.

```ts
const response: unknown[] = [
  { id: 1, text: "Привіт!", author: "Олена" },
  { id: "2", text: "Помилковий id" },
  null,
  { id: 3, text: "Як справи?", author: "Іван" },
];
// Очікувано: виводяться лише 2 повідомлення
```

<details><summary>Рішення</summary>

```ts
interface Message {
  id: number;
  text: string;
  author: string;
}

function isMessage(value: unknown): value is Message {
  return (
    typeof value === "object" &&
    value !== null &&
    "id" in value && typeof value.id === "number" &&
    "text" in value && typeof value.text === "string" &&
    "author" in value && typeof value.author === "string"
  );
}

const messages = response.filter(isMessage); // Message[]
messages.forEach((m) => console.log(`${m.author}: ${m.text}`));
// Олена: Привіт!
// Іван: Як справи?
```

</details>

## ❌ Типові помилки початківців

| Помилка | Чому | Як правильно |
|---|---|---|
| Не типізують параметри callback, що оголошений окремо | Отримують `implicit any` | Описати `type Handler = (x: number) => void` |
| Optional параметр перед обов'язковим | Синтаксична помилка TS | Optional — в кінці списку, або об'єкт параметрів |
| `if (!count)` для числа | `0` вважається «відсутнім» | `if (count === undefined)` |
| `typeof x === "object"` без `x !== null` | `typeof null === "object"` | Завжди додавати перевірку на `null` |
| Звертаються до `error.message` в `catch` | `error` має тип `unknown` | `if (error instanceof Error)` |
| Стан через кілька boolean (`isLoading`, `isError`) | Можливі суперечливі комбінації | Discriminated union з полем `status` |
| Type guard повертає `boolean` замість `value is T` | Тип після перевірки не звужується | Писати type predicate `value is T` |
| Використовують `enum` у Vite-проєкті з `erasableSyntaxOnly` | Помилка компіляції | `as const` об'єкт або literal union |

## 🏠 Домашнє завдання (~4 год)

Гілка `homework-03` у вашому TS-репозиторії, здача — Pull Request. У описі PR коротко поясніть, де використали кожен вид narrowing.

### 1. Базовий — «Калькулятор доставки» (≈1 год)

Файл `src/delivery.ts`. Функція `calcDelivery({ weightKg, distanceKm, express = false, promoCode }: DeliveryOptions): number`, де `promoCode` — optional. Опишіть `DeliveryOptions`. Тип функції-форматувача `type Formatter = (n: number) => string` і два форматувачі (UAH, USD). Мінімум 4 приклади виклику.

### 2. Базовий — «Нормалізація вводу» (≈45 хв)

Файл `src/normalize.ts`. Функція `normalizePhone(input: string | number | null | undefined): string | null` — приймає номер у різних форматах (`380671234567`, `"+38 (067) 123-45-67"`, `null`) і повертає `"+380671234567"` або `null`. Використайте `typeof` і перевірки на `null`/`undefined`.

### 3. Середній — «Сповіщення» (≈1.5 год)

Файл `src/notifications.ts`. Discriminated union `AppNotification` з 4 варіантами: `message` (`from`, `text`), `like` (`from`, `postId`), `follow` (`from`), `system` (`level: "info" | "warning"`, `text`). Функція `formatNotification` зі `switch` і exhaustive check через `never`. Функція `countByType(list: AppNotification[]): Record<string, number>` (підказка: `Record<string, number>` — об'єкт з рядковими ключами і числовими значеннями; детально в уроці 04).

### 4. ⭐ Просунутий — «Безпечний fetch» (≈45 хв)

Файл `src/safe-fetch.ts`. Завантажте `https://jsonplaceholder.typicode.com/posts`, отримайте дані як `unknown`, напишіть type guard `isPost` і функцію `fetchPosts(): Promise<Post[]>`, яка повертає лише валідні пости без використання `as`. Помилки мережі обробіть у `try/catch` з `instanceof Error`. Замість `enum` для статусів результату використайте `as const`.

### Критерії оцінювання

| Критерій | Бали |
|---|:---:|
| Здано через PR, `npm run build` без помилок, немає `any` | 10 |
| Завдання 1: optional/default параметри, деструктуризація, function type | 20 |
| Завдання 2: коректний narrowing з `typeof` і `null`-перевірками | 20 |
| Завдання 3: discriminated union, exhaustive check з `never` | 25 |
| Завдання 4: type guard без `as`, обробка помилок з `instanceof`, `as const` | 20 |
| Пояснення в описі PR | 5 |
| **Разом** | **100** |

## ❓ Питання для самоперевірки

1. Навіщо явно вказувати тип значення, що повертається, якщо TS може його вивести?
2. Яка різниця між optional параметром і параметром зі значенням за замовчуванням?
3. Чим відрізняються `void` і `never`?
4. Що таке narrowing? Назвіть 4 способи звузити тип.
5. Чому в `catch (error)` не можна одразу написати `error.message`?
6. Що таке discriminated union і яку проблему він розв'язує?
7. Як працює exhaustive check з `never`?
8. Чим type guard (`value is T`) відрізняється від функції, що повертає `boolean`?
9. Чому в нових проєктах часто обирають `as const` замість `enum`?

<details><summary>Відповіді (для викладача)</summary>

1. Анотація фіксує «контракт»: помилка з'явиться всередині функції, а не в місцях виклику; код легше читати.
2. Optional (`x?: T`) має тип `T | undefined` і всередині треба обробляти `undefined`; default (`x = 5`) підставляє значення, тому всередині тип просто `T`.
3. `void` — функція завершується, але нічого корисного не повертає; `never` — функція ніколи не завершується нормально (кидає помилку / нескінченний цикл), або це «неможливий» тип.
4. Звуження union до конкретного типу через перевірки: `typeof`, `in`, `instanceof`, перевірка на `null`/truthiness, порівняння discriminant-поля, type guard.
5. У strict-режимі `error` має тип `unknown` (кинути можна будь-що), тож спершу перевіряють `error instanceof Error`.
6. Union об'єктів зі спільним literal-полем (`status`), за яким TS розрізняє варіанти. Унеможливлює суперечливі стани (одночасно loading і error) і дає точні типи в кожній гілці.
7. У `default` значення передається у функцію з параметром `never`; якщо якийсь варіант не оброблено, значення не є `never` → помилка компіляції.
8. Type predicate каже TS звузити тип аргументу, коли функція повертає `true`; звичайний `boolean` нічого не звужує.
9. `as const` — звичайний JS без особливого синтаксису (стирається при компіляції), дозволяє передавати рядкові літерали напряму, сумісний з `erasableSyntaxOnly` і запуском `.ts` у Node.

</details>

## 📚 Корисні ресурси

- [TypeScript Handbook — More on Functions](https://www.typescriptlang.org/docs/handbook/2/functions.html)
- [TypeScript Handbook — Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html)
- [TypeScript Handbook — Enums](https://www.typescriptlang.org/docs/handbook/enums.html)
- [TSConfig — erasableSyntaxOnly](https://www.typescriptlang.org/tsconfig/#erasableSyntaxOnly)
- [MDN — typeof](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/typeof)
- [MDN — instanceof](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/instanceof)

**Наступний урок:** [04-generics-utility-types.md](04-generics-utility-types.md) — Generics та utility types
