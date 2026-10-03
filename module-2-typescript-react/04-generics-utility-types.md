# Урок 04. Generics та utility types

> **Модуль 2. TypeScript та Основи React** · Аудиторно: 2 год · Самостійно: 4 год

## 🎯 Мета уроку

Навчитися писати код, який працює з різними типами даних і не втрачає типобезпеки (generics), та використовувати вбудовані utility types, щоб створювати нові типи з існуючих замість копіювання.

**Після уроку студент зможе:**

- писати generic-функції та generic-інтерфейси (`<T>`);
- обмежувати generics через `extends` і використовувати `keyof`;
- застосовувати `Partial`, `Required`, `Pick`, `Omit`, `Record`, `ReturnType`;
- створювати нові типи з існуючих замість дублювання;
- типізувати універсальну обгортку для відповіді API (`ApiResponse<T>`).

## 📋 Передумови

- Уроки 01–03: `interface`/`type`, union, literal types, narrowing, discriminated unions, `as const`.
- Методи масивів (`map`, `filter`, `find`), `fetch` та `async/await` з Модуля 1.

## ⏱ План заняття (для викладача)

| Час | Етап | Що робимо |
|---|---|---|
| 0:00–0:10 | Розминка | Перевірка ДЗ; проблема: функція `first()` для масиву будь-чого — `any` втрачає тип |
| 0:10–0:35 | Теорія + live coding | Generic-функції, inference аргументів, кілька параметрів типу |
| 0:35–0:50 | Теорія | Generic-інтерфейси і типи, constraints з `extends`, `keyof` |
| 0:50–1:15 | Теорія + live coding | Utility types: `Partial`, `Required`, `Pick`, `Omit`, `Record`, `ReturnType` |
| 1:15–1:25 | Live coding | `ApiResponse<T>` і generic `fetchJson<T>` |
| 1:25–1:55 | Практика в класі | Завдання 1–3 |
| 1:55–2:00 | Підсумок | Питання, пояснення ДЗ |

## 📖 Теорія

### Проблема: функція для «будь-якого» типу

Потрібна функція, що повертає перший елемент масиву. Для чисел, рядків, користувачів...

```ts
// Варіант 1: окрема функція для кожного типу — дублювання
function firstNumber(arr: number[]): number | undefined { return arr[0]; }
function firstString(arr: string[]): string | undefined { return arr[0]; }

// Варіант 2: any — працює, але тип втрачено
function firstAny(arr: any[]): any { return arr[0]; }
const x = firstAny(["a", "b"]); // x: any — жодних підказок, жодних перевірок
x.toFixed(); // TS мовчить, а під час запуску — TypeError
```

### Generic-функції

**Generic** — це «параметр для типу». Як функція приймає значення-аргументи, так generic приймає **тип-аргумент**.

```ts
function first<T>(arr: T[]): T | undefined {
  return arr[0];
}

const n = first([10, 20, 30]);        // T = number → n: number | undefined
const s = first(["Київ", "Львів"]);    // T = string → s: string | undefined
const u = first([{ name: "Олена" }]);  // T = { name: string }

console.log(n, s, u); // 10 Київ { name: 'Олена' }
```

> 💡 **Аналогія.** Generic — як коробка з наклейкою «Що всередині: ___». Коли кладете туди яблука, наклейка стає «яблука», і всі знають, що дістануть саме яблука. З `any` — коробка без наклейки: що дістанете — сюрприз.

- `<T>` — оголошення параметра типу (назва довільна; `T` від *Type* — традиція).
- TS **сам виводить** `T` з аргументів. Можна вказати явно: `first<string>(["a"])`.
- Generic зв'язує вхід і вихід: «що прийшло — те й повернеться».

Ви вже користувалися generics, не знаючи про це:

```ts
const tags: Array<string> = ["ts"];       // Array<T>
const p: Promise<number> = Promise.resolve(42); // Promise<T>
const ids = new Set<number>([1, 2, 3]);   // Set<T>
const cache = new Map<string, boolean>(); // Map<K, V>
```

#### Кілька параметрів типу

```ts
function makePair<K, V>(key: K, value: V): [K, V] {
  return [key, value];
}

const pair = makePair("age", 21); // [string, number]

// Generic + callback: власна версія map
function mapArray<T, R>(items: T[], transform: (item: T) => R): R[] {
  const result: R[] = [];
  for (const item of items) {
    result.push(transform(item));
  }
  return result;
}

const lengths = mapArray(["React", "TS"], (word) => word.length); // number[]
console.log(lengths); // [ 5, 2 ]
```

Generic arrow function:

```ts
const last = <T,>(arr: T[]): T | undefined => arr[arr.length - 1];
// кома в <T,> потрібна лише у .tsx файлах, щоб JSX не сплутав <T> з тегом
```

### Generic-інтерфейси і типи

```ts
interface Box<T> {
  value: T;
  label: string;
}

const numberBox: Box<number> = { value: 42, label: "Відповідь" };
const userBox: Box<{ name: string }> = { value: { name: "Іван" }, label: "Користувач" };

// Пагінований список — однакова «обгортка» для будь-яких даних
interface Paginated<T> {
  items: T[];
  page: number;
  totalPages: number;
}

interface Todo { id: number; title: string; done: boolean }

const todosPage: Paginated<Todo> = {
  items: [{ id: 1, title: "Вивчити generics", done: false }],
  page: 1,
  totalPages: 5,
};
```

Параметр типу може мати значення за замовчуванням:

```ts
interface ApiError<TDetails = string> {
  code: number;
  details: TDetails;
}

const e1: ApiError = { code: 404, details: "Not found" };              // TDetails = string
const e2: ApiError<string[]> = { code: 422, details: ["email", "age"] };
```

### Обмеження (constraints) з `extends`

Іноді `T` не може бути **зовсім** будь-яким. Наприклад, нам потрібна властивість `length`:

```ts
function logLength<T>(value: T): void {
  console.log(value.length);
  // ❌ Error: Property 'length' does not exist on type 'T'.
}

// Обмеження: T — будь-що, у чого є length: number
function logLength2<T extends { length: number }>(value: T): T {
  console.log(value.length);
  return value;
}

logLength2("Привіт");   // 6
logLength2([1, 2, 3]);  // 3
logLength2(42);
// ❌ Error: Argument of type 'number' is not assignable to parameter of type '{ length: number; }'.
```

Практичний приклад — знайти елемент за `id` у будь-якому масиві сутностей:

```ts
interface WithId {
  id: number;
}

function findById<T extends WithId>(items: T[], id: number): T | undefined {
  return items.find((item) => item.id === id);
}

const products = [
  { id: 1, title: "Чашка", price: 150 },
  { id: 2, title: "Футболка", price: 450 },
];

const found = findById(products, 2); // тип: { id: number; title: string; price: number } | undefined
console.log(found?.title); // Футболка — тип T збережено повністю, не лише WithId
```

> 💡 `extends` у generic означає «має бути сумісним з», а не «наслідує клас».

### `keyof` — тип ключів об'єкта

`keyof T` — union усіх ключів типу `T`:

```ts
interface User {
  id: number;
  name: string;
  email: string;
}

type UserKey = keyof User; // "id" | "name" | "email"

const key: UserKey = "email"; // ✅
const bad: UserKey = "age";   // ❌ Error: Type '"age"' is not assignable to type 'keyof User'.
```

Разом з generics `keyof` дає дуже безпечні функції. `T[K]` — **indexed access type**: «тип властивості `K` в об'єкті `T`».

```ts
function getProp<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const user: User = { id: 1, name: "Олена", email: "olena@ex.com" };

const userName = getProp(user, "name"); // тип: string
const userId = getProp(user, "id");     // тип: number
getProp(user, "phone");
// ❌ Error: Argument of type '"phone"' is not assignable to parameter of type 'keyof User'.

// Сортування масиву об'єктів за будь-яким полем
function sortBy<T>(items: T[], key: keyof T): T[] {
  return [...items].sort((a, b) => (a[key] > b[key] ? 1 : a[key] < b[key] ? -1 : 0));
}

console.log(sortBy(products, "price").map((p) => p.title)); // [ 'Чашка', 'Футболка' ]
```

Тепер зрозумілий патерн з уроку 03:

```ts
const ORDER_STATUS = { Pending: "PENDING", Paid: "PAID" } as const;
// typeof ORDER_STATUS        → тип об'єкта { readonly Pending: "PENDING"; readonly Paid: "PAID" }
// keyof typeof ORDER_STATUS  → "Pending" | "Paid"
// (typeof ORDER_STATUS)[keyof typeof ORDER_STATUS] → "PENDING" | "PAID"
```

> 💡 `typeof` у позиції **типу** (після `:` або в `type X = ...`) бере тип існуючої змінної. Це не той самий `typeof`, що повертає рядок `"string"` під час виконання.

### Utility types — вбудовані «перетворювачі» типів

TypeScript має готові generic-типи, які створюють новий тип з існуючого. Візьмемо базовий:

```ts
interface Product {
  id: number;
  title: string;
  price: number;
  description: string;
  rating?: number;
}
```

#### `Partial<T>` — усі поля необов'язкові

Ідеально для оновлення: передаємо лише те, що змінилося.

```ts
function updateProduct(product: Product, changes: Partial<Product>): Product {
  return { ...product, ...changes };
}

const cup: Product = { id: 1, title: "Чашка", price: 150, description: "Керамічна" };
const updated = updateProduct(cup, { price: 120 }); // ✅ лише price
console.log(updated.price); // 120
```

#### `Required<T>` — усі поля обов'язкові

```ts
type CompleteProduct = Required<Product>; // rating тепер теж обов'язковий

const full: CompleteProduct = { id: 2, title: "Книга", price: 300, description: "TS", rating: 5 };
```

#### `Pick<T, Keys>` — взяти лише деякі поля

```ts
type ProductPreview = Pick<Product, "id" | "title" | "price">;
// { id: number; title: string; price: number }

const preview: ProductPreview = { id: 1, title: "Чашка", price: 150 };
```

#### `Omit<T, Keys>` — усі поля, крім вказаних

```ts
// Нова сутність: id ще немає — його згенерує сервер
type NewProduct = Omit<Product, "id">;

const draft: NewProduct = { title: "Рюкзак", price: 1200, description: "Міський" };
```

#### `Record<Keys, Value>` — об'єкт-словник

```ts
type Theme = "light" | "dark";

const themeColors: Record<Theme, string> = {
  light: "#ffffff",
  dark: "#121212",
}; // якщо забути один ключ — помилка

// Словник з довільними рядковими ключами
const stock: Record<string, number> = { cup: 12, shirt: 0 };

// Групування товарів за категорією
type Category = "electronics" | "books";
const byCategory: Record<Category, Product[]> = { electronics: [], books: [] };
```

#### `ReturnType<typeof fn>` — тип того, що повертає функція

```ts
function createUser(name: string) {
  return { id: Date.now(), name, createdAt: new Date().toISOString() };
}

type CreatedUser = ReturnType<typeof createUser>;
// { id: number; name: string; createdAt: string }
```

Корисно, коли тип «живе» у функції (наприклад, у бібліотеці), а описувати його вручну не хочеться. Для async-функцій додайте `Awaited`: `Awaited<ReturnType<typeof fetchUser>>` — «розпаковує» `Promise`.

#### Комбінування utility types

```ts
// Форма редагування: id не можна змінювати, решта — необов'язкова
type ProductEditForm = Partial<Omit<Product, "id">>;

// Обов'язкові title і price, решта — як є
type ProductInput = Pick<Product, "title" | "price"> & Partial<Omit<Product, "id" | "title" | "price">>;
```

| Utility type | Що робить | Типовий випадок |
|---|---|---|
| `Partial<T>` | Всі поля `?` | PATCH-оновлення, чернетка форми |
| `Required<T>` | Всі поля обов'язкові | «Повністю заповнений» об'єкт |
| `Readonly<T>` | Всі поля `readonly` | Незмінні конфіги, стан |
| `Pick<T, K>` | Лише поля `K` | Прев'ю, картка у списку |
| `Omit<T, K>` | Все, крім `K` | Створення без `id` |
| `Record<K, V>` | Об'єкт з ключами `K` і значеннями `V` | Словники, групування, мапи кольорів |
| `ReturnType<F>` | Тип результату функції | Тип з бібліотечної функції |

> 💡 Головна ідея: **одне джерело правди**. Змінили `Product` — автоматично оновилися `NewProduct`, `ProductPreview` і всі похідні типи.

### Обгортка для відповіді API: `ApiResponse<T>`

Майже будь-який запит може завершитися успіхом або помилкою. Поєднаємо generics з discriminated union з уроку 03:

```ts
type ApiResponse<T> =
  | { ok: true; data: T }
  | { ok: false; error: string; status?: number };

async function fetchJson<T>(url: string): Promise<ApiResponse<T>> {
  try {
    const response = await fetch(url);
    if (!response.ok) {
      return { ok: false, error: response.statusText, status: response.status };
    }
    const data = (await response.json()) as T; // довіряємо формату API
    return { ok: true, data };
  } catch (error) {
    const message = error instanceof Error ? error.message : "Невідома помилка";
    return { ok: false, error: message };
  }
}
```

Використання — тип даних передаємо явно, бо TS не може вгадати, що прийде з мережі:

```ts
interface Post {
  userId: number;
  id: number;
  title: string;
  body: string;
}

const result = await fetchJson<Post[]>("https://jsonplaceholder.typicode.com/posts");

if (result.ok) {
  console.log(`Постів: ${result.data.length}`); // result.data: Post[]
  console.log(result.data[0]?.title);
} else {
  console.log(`Помилка ${result.status ?? ""}: ${result.error}`); // result.error: string
}

// Та сама функція — для одного поста (беремо лише потрібні поля)
const postResult = await fetchJson<Pick<Post, "id" | "title">>(
  "https://jsonplaceholder.typicode.com/posts/1",
);
```

Одна функція `fetchJson` обслуговує всі ендпоінти, а тип даних завжди точний. Цей патерн ви використаєте в React (урок 09 — завантаження даних у `useEffect`, урок 11 — власний hook `useFetch<T>`).

## 🛠 Практика в класі

### Завдання 1. Generic-утиліти для масивів

Напишіть з generics (без `any`):

1. `lastItem<T>(arr: T[]): T | undefined`.
2. `uniqueBy<T, K extends keyof T>(items: T[], key: K): T[]` — прибирає дублікати за значенням поля.
3. `groupBy<T, K extends keyof T>(items: T[], key: K): Record<string, T[]>`.

```ts
const orders = [
  { id: 1, city: "Київ", total: 500 },
  { id: 2, city: "Львів", total: 300 },
  { id: 3, city: "Київ", total: 700 },
];
console.log(lastItem(orders)?.id);              // 3
console.log(uniqueBy(orders, "city").length);   // 2
console.log(Object.keys(groupBy(orders, "city"))); // [ 'Київ', 'Львів' ]
```

<details><summary>Рішення</summary>

```ts
function lastItem<T>(arr: T[]): T | undefined {
  return arr[arr.length - 1];
}

function uniqueBy<T, K extends keyof T>(items: T[], key: K): T[] {
  const seen = new Set<T[K]>();
  return items.filter((item) => {
    if (seen.has(item[key])) return false;
    seen.add(item[key]);
    return true;
  });
}

function groupBy<T, K extends keyof T>(items: T[], key: K): Record<string, T[]> {
  const result: Record<string, T[]> = {};
  for (const item of items) {
    const groupKey = String(item[key]);
    (result[groupKey] ??= []).push(item); // ??= створює масив, якщо його ще немає
  }
  return result;
}
```

</details>

### Завдання 2. Типи для профілю користувача

Дано базовий тип:

```ts
interface UserProfile {
  id: number;
  email: string;
  password: string;
  name: string;
  avatarUrl?: string;
  bio?: string;
}
```

Створіть **без копіювання полів**:

1. `PublicProfile` — все, крім `password`.
2. `RegisterData` — тільки `email`, `password`, `name`.
3. `ProfileUpdate` — будь-яка підмножина полів, крім `id` і `email`.
4. `type NotificationSettings = Record<"email" | "push" | "sms", boolean>`.
5. Функцію `toPublic(user: UserProfile): PublicProfile`.

<details><summary>Рішення</summary>

```ts
type PublicProfile = Omit<UserProfile, "password">;
type RegisterData = Pick<UserProfile, "email" | "password" | "name">;
type ProfileUpdate = Partial<Omit<UserProfile, "id" | "email">>;
type NotificationSettings = Record<"email" | "push" | "sms", boolean>;

function toPublic(user: UserProfile): PublicProfile {
  const { password, ...rest } = user; // rest-деструктуризація відкидає password
  void password; // явно позначаємо, що змінна не використовується
  return rest;
}

const settings: NotificationSettings = { email: true, push: false, sms: false };
```

</details>

### Завдання 3. `ApiResponse<T>` у дії

Використайте `fetchJson<T>` з теорії. Опишіть `interface PostComment { postId: number; id: number; name: string; email: string; body: string }` та завантажте `https://jsonplaceholder.typicode.com/comments?postId=1`. Виведіть кількість коментарів і email авторів. Потім спробуйте неіснуючий URL (`.../comments-404`) і переконайтеся, що спрацьовує гілка помилки.

<details><summary>Рішення</summary>

```ts
interface PostComment {
  postId: number;
  id: number;
  name: string;
  email: string;
  body: string;
}

const res = await fetchJson<PostComment[]>(
  "https://jsonplaceholder.typicode.com/comments?postId=1",
);

if (res.ok) {
  console.log(`Коментарів: ${res.data.length}`); // Коментарів: 5
  console.log(res.data.map((c) => c.email));
} else {
  console.log("Помилка:", res.error);
}

const bad = await fetchJson<PostComment[]>("https://jsonplaceholder.typicode.com/comments-404");
console.log(bad.ok); // false
```

> Назвали тип `PostComment`, бо `Comment` вже існує в браузерних типах DOM — так уникаємо плутанини.

</details>

## ❌ Типові помилки початківців

| Помилка | Чому | Як правильно |
|---|---|---|
| `any` замість generic | Тип втрачається на виході | `function f<T>(x: T): T` |
| Generic, який ніде не зв'язує типи: `function log<T>(x: T): void` | Зайва складність, `unknown` достатньо | Generic потрібен, коли тип входу впливає на тип виходу |
| Звертаються до властивості `T` без обмеження | `T` може бути будь-чим | `T extends { length: number }` |
| `key: string` замість `key: keyof T` | Можна передати неіснуючий ключ | `K extends keyof T` |
| Копіюють інтерфейс, щоб прибрати одне поле | Два джерела правди розсинхронізуються | `Omit<T, "field">` |
| Плутають `Pick` і `Omit` | Протилежна логіка | `Pick` — «залиш ці», `Omit` — «прибери ці» |
| `ReturnType<createUser>` без `typeof` | `ReturnType` приймає тип, а не значення | `ReturnType<typeof createUser>` |
| Думають, що `fetchJson<User>` перевіряє дані | Generic — лише інструкція компілятору | Валідувати дані окремо (type guard з уроку 03) |

## 🏠 Домашнє завдання (~4 год)

Гілка `homework-04`, здача — Pull Request у ваш TS-репозиторій. Жодного `any`.

### 1. Базовий — «Generic-сховище» (≈1 год)

Файл `src/storage.ts`. Напишіть generic-функцію `createStorage<T>()`, що повертає об'єкт з методами `add(item: T)`, `getAll(): T[]`, `find(predicate: (item: T) => boolean): T | undefined`, `remove(predicate)` (підказка: замикання з Модуля 1, урок 13). Створіть два сховища: для `Todo` і для `Contact`; продемонструйте, що в сховище todo не можна додати контакт.

### 2. Базовий — «Типи магазину» (≈45 хв)

Файл `src/shop-types.ts`. Базовий `interface Product` (8+ полів, деякі optional). Через utility types створіть: `ProductCardData` (Pick), `CreateProductDto` (Omit `id`, `createdAt`), `UpdateProductDto` (Partial), `StockByCategory` (Record). Напишіть по одній функції, що використовує кожен тип.

### 3. Середній — «API-клієнт» (≈1.5 год)

Файл `src/api-client.ts`. На основі `ApiResponse<T>` і `fetchJson<T>` створіть функції `getUsers()`, `getUserPosts(userId: number)`, `getPostComments(postId: number)` для JSONPlaceholder. Виведіть: ім'я першого користувача → кількість його постів → кількість коментарів до першого поста. Обробіть гілку помилки на кожному кроці.

### 4. ⭐ Просунутий — «Типобезпечна таблиця» (≈45 хв)

Файл `src/table.ts`. Функція `printTable<T, K extends keyof T>(rows: T[], columns: K[]): void`, яка виводить у консоль (`console.table` або власне форматування) лише вибрані колонки. Додайте `sortBy<T>(rows: T[], key: keyof T, direction: "asc" | "desc")`. Покажіть, що передача неіснуючої колонки — помилка компіляції (закоментований рядок з поясненням).

### Критерії оцінювання

| Критерій | Бали |
|---|:---:|
| Здано через PR, `npm run build` без помилок, немає `any` | 10 |
| Завдання 1: коректний generic, типобезпека між сховищами | 25 |
| Завдання 2: правильне використання 4 utility types, без копіювання полів | 20 |
| Завдання 3: `ApiResponse<T>`, обробка помилок, ланцюжок запитів | 25 |
| Завдання 4: `keyof`, constraints, демонстрація помилки компіляції | 15 |
| Читабельність: зрозумілі назви параметрів типів, коментарі | 5 |
| **Разом** | **100** |

## ❓ Питання для самоперевірки

1. Яку проблему розв'язують generics порівняно з `any`?
2. Як TS визначає, чому дорівнює `T` у виклику `first([1, 2, 3])`?
3. Що означає `T extends { id: number }` у generic?
4. Що поверне `keyof` для `interface Point { x: number; y: number }`?
5. Що таке `T[K]` у сигнатурі `getProp<T, K extends keyof T>(obj: T, key: K): T[K]`?
6. Чим відрізняються `Pick` і `Omit`? Коли зручніше кожен?
7. Як отримати тип, що повертає функція, не описуючи його вручну?
8. Навіщо обгортка `ApiResponse<T>` замість просто повернення `T` або кидання помилки?

<details><summary>Відповіді (для викладача)</summary>

1. Generics дозволяють писати універсальний код, зберігаючи зв'язок між типами входу і виходу; `any` вимикає перевірки й «губить» тип.
2. Через inference з аргументів: масив `number[]` → `T = number`.
3. Обмеження: `T` може бути будь-яким типом, у якому є поле `id: number`; всередині функції можна звертатися до `.id`.
4. `"x" | "y"`.
5. Indexed access type — тип значення властивості `K` в об'єкті `T` (наприклад, для `K = "name"` → `string`).
6. `Pick` залишає перелічені поля, `Omit` — прибирає перелічені. `Pick` — коли потрібно мало полів; `Omit` — коли треба прибрати 1–2 поля з великого типу.
7. `ReturnType<typeof fn>` (для async — `Awaited<ReturnType<typeof fn>>`).
8. Discriminated union змушує обробити і успіх, і помилку (через `if (result.ok)`), дає точний тип `data` і не потребує `try/catch` у кожному місці виклику.

</details>

## 📚 Корисні ресурси

- [TypeScript Handbook — Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html)
- [TypeScript Handbook — Keyof Type Operator](https://www.typescriptlang.org/docs/handbook/2/keyof-types.html)
- [TypeScript Handbook — Indexed Access Types](https://www.typescriptlang.org/docs/handbook/2/indexed-access-types.html)
- [TypeScript Handbook — Typeof Type Operator](https://www.typescriptlang.org/docs/handbook/2/typeof-types.html)
- [TypeScript — Utility Types (повний список)](https://www.typescriptlang.org/docs/handbook/utility-types.html)
- [JSONPlaceholder — Guide (ресурси та вкладені маршрути)](https://jsonplaceholder.typicode.com/guide/)

**Наступний урок:** [05-react-intro-vite-jsx.md](05-react-intro-vite-jsx.md) — Вступ у React: Vite, JSX, перший компонент
