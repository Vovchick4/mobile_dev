# Урок 02. Interfaces, Types, union/intersection, literal types

> **Модуль 2. TypeScript та Основи React** · Аудиторно: 2 год · Самостійно: 4 год

## 🎯 Мета уроку

Навчитися описувати «форму» об'єктів — користувачів, товарів, відповідей API — за допомогою `interface` і `type`, комбінувати типи та обмежувати значення конкретними варіантами.

**Після уроку студент зможе:**

- описувати об'єкти через `interface` і `type` та обирати між ними;
- використовувати optional (`?`) і `readonly` властивості;
- розширювати типи через `extends` та intersection (`&`);
- створювати union types (`|`) і literal types (`"light" | "dark"`);
- типізувати масив об'єктів на основі реальної відповіді API.

## 📋 Передумови

- Урок 01: базові типи, `strict`, annotations vs inference, `unknown`.
- Об'єкти, деструктуризація, JSON (Модуль 1, урок 08), `fetch` + `async/await` (урок 16).
- Налаштований TS-проєкт з уроку 01 (або TypeScript Playground).

## ⏱ План заняття (для викладача)

| Час | Етап | Що робимо |
|---|---|---|
| 0:00–0:10 | Розминка | Перевірка ДЗ, проблема: як описати об'єкт `user`, щоб не повторювати тип 5 разів |
| 0:10–0:30 | Теорія | Object types, `interface`, optional, `readonly` |
| 0:30–0:45 | Теорія | `type` alias, порівняння `interface` vs `type` |
| 0:45–1:05 | Теорія + live coding | `extends`, union, intersection, literal types |
| 1:05–1:20 | Live coding | Типізуємо відповідь JSONPlaceholder `/users` |
| 1:20–1:55 | Практика в класі | Завдання 1–3 |
| 1:55–2:00 | Підсумок | Питання, пояснення ДЗ |

## 📖 Теорія

### Object types: опис форми об'єкта

В уроці 01 ми писали тип об'єкта прямо в анотації:

```ts
const user: { name: string; age: number } = { name: "Олена", age: 21 };
```

Це працює, але якщо той самий тип потрібен у 5 функціях — доведеться копіювати його 5 разів. Тому типу дають **ім'я**.

> 💡 **Аналогія.** Тип об'єкта — як креслення або анкета: «у користувача мають бути ім'я (текст) і вік (число)». Кожен конкретний користувач — заповнена анкета.

### `interface`

```ts
interface User {
  id: number;
  name: string;
  email: string;
}

const olena: User = { id: 1, name: "Олена", email: "olena@example.com" };

function getDisplayName(user: User): string {
  return `${user.name} <${user.email}>`;
}

console.log(getDisplayName(olena)); // Олена <olena@example.com>
```

TS перевіряє і зайві, і відсутні поля:

```ts
const bad1: User = { id: 2, name: "Іван" };
// ❌ Error: Property 'email' is missing in type '{ id: number; name: string; }' but required in type 'User'.

const bad2: User = { id: 3, name: "Марта", email: "m@ex.com", age: 20 };
// ❌ Error: Object literal may only specify known properties, and 'age' does not exist in type 'User'.
```

> 💡 Назви типів та інтерфейсів пишуть у **PascalCase**: `User`, `ProductCard`, `WeatherResponse`.

### Optional (`?`) і `readonly` властивості

```ts
interface Product {
  readonly id: number;   // не можна змінити після створення
  title: string;
  price: number;
  discount?: number;     // необов'язкове поле (може бути відсутнім)
}

const phone: Product = { id: 101, title: "Смартфон", price: 12000 }; // ✅ без discount

phone.price = 11500;   // ✅
phone.id = 999;
// ❌ Error: Cannot assign to 'id' because it is a read-only property.
```

Optional-поле має тип `number | undefined`, тому перед використанням його треба перевірити:

```ts
function getFinalPrice(product: Product): number {
  // product.discount має тип number | undefined
  const discount = product.discount ?? 0; // ?? — значення за замовчуванням
  return product.price - discount;
}

console.log(getFinalPrice(phone)); // 11500
console.log(getFinalPrice({ id: 102, title: "Чохол", price: 300, discount: 50 })); // 250
```

> ⚠️ `readonly` — перевірка лише на рівні TypeScript. Під час виконання JS об'єкт усе одно можна змінити. Це «домовленість, яку перевіряє компілятор».

### Вкладені об'єкти та масиви

```ts
interface Address {
  city: string;
  street: string;
}

interface Customer {
  name: string;
  address: Address;      // вкладений тип
  phones: string[];      // масив рядків
  orders: Order[];       // масив об'єктів
}

interface Order {
  id: number;
  total: number;
}
```

> 💡 Порядок оголошення інтерфейсів не важливий — `Order` можна використати до того, як він описаний нижче.

### `type` alias

`type` дає ім'я **будь-якому** типу — не лише об'єкту.

```ts
type ID = number | string;            // union (див. нижче)
type Coordinates = [number, number];  // tuple
type Theme = "light" | "dark";        // literal union

type Point = {                        // об'єкт — як interface
  x: number;
  y: number;
};

const userId: ID = "abc-123";
const kyiv: Coordinates = [50.45, 30.52];
const theme: Theme = "dark";
const start: Point = { x: 0, y: 0 };
```

### `interface` vs `type` — що обрати?

| Можливість | `interface` | `type` |
|---|:---:|:---:|
| Описати об'єкт | ✅ | ✅ |
| Розширити інший тип | `extends` | `&` (intersection) |
| Union: `A \| B` | ❌ | ✅ |
| Tuple, примітив, literal: `"a" \| "b"` | ❌ | ✅ |
| Declaration merging (два `interface User` зливаються в один) | ✅ | ❌ (помилка «Duplicate identifier») |
| Повідомлення про помилки | трохи читабельніші | нормальні |

```ts
// Declaration merging — інтерфейси з однаковим ім'ям об'єднуються
interface Settings {
  language: string;
}
interface Settings {
  notifications: boolean;
}
const s: Settings = { language: "uk", notifications: true }; // ✅ потрібні обидва поля
```

**Практичне правило:**

- для **об'єктів** (props компонентів, моделі даних) — `interface` або `type`, головне — **однаково в усьому проєкті**;
- для **union, tuple, literal** — тільки `type`.

> 💡 У багатьох React-командах для простоти пишуть `type` всюди, в інших — `interface` для об'єктів. Обидва підходи нормальні; на стажуванні дотримуйтесь стилю команди.

### Розширення: `extends`

```ts
interface Animal {
  name: string;
}

interface Pet extends Animal {
  owner: string;
}

const cat: Pet = { name: "Мурчик", owner: "Олена" }; // ✅ поля з обох інтерфейсів
```

Практичний приклад — базова сутність з полями, що є в усіх записах бази даних:

```ts
interface BaseEntity {
  readonly id: number;
  createdAt: string;
}

interface Todo extends BaseEntity {
  title: string;
  completed: boolean;
}

interface Review extends BaseEntity {
  text: string;
  author: string;
}

const todo: Todo = {
  id: 1,
  createdAt: "2026-10-01T10:00:00Z",
  title: "Вивчити interfaces",
  completed: false,
};
```

Можна розширювати кілька інтерфейсів одночасно: `interface Admin extends User, Permissions {}`.

### Union types (`|`) — «або»

Union означає: значення може бути **одного з** перелічених типів.

```ts
type ID = number | string;

function printId(id: ID): void {
  console.log(`ID: ${id}`);
}

printId(101);       // ID: 101
printId("a-202");   // ID: a-202
printId(true);      // ❌ Error: Argument of type 'boolean' is not assignable to parameter of type 'ID'.
```

З union можна використовувати лише те, що є **в усіх** варіантах:

```ts
function shout(id: ID) {
  return id.toUpperCase();
  // ❌ Error: Property 'toUpperCase' does not exist on type 'string | number'.
}
```

Щоб використати метод конкретного типу, треба спочатку перевірити тип (`typeof id === "string"`) — це narrowing, детально в уроці 03.

### Intersection types (`&`) — «і»

Intersection об'єднує кілька типів в один: об'єкт має містити **всі** поля.

```ts
type HasName = { name: string };
type HasEmail = { email: string };

type Contact = HasName & HasEmail;

const contact: Contact = { name: "Іван", email: "ivan@example.com" }; // ✅ обидва поля

// Аналог extends для type:
type BaseEntity2 = { id: number; createdAt: string };
type Note = BaseEntity2 & { text: string };
```

| | Union `A \| B` | Intersection `A & B` |
|---|---|---|
| Значення | або A, або B | одночасно і A, і B |
| Аналогія | «чай **або** кава» | «квиток **і** паспорт» |
| Доступні поля | лише спільні | всі поля обох типів |

### Literal types — конкретні значення як тип

Тип може бути не просто `string`, а **конкретним рядком**:

```ts
type Theme = "light" | "dark" | "system";
type OrderStatus = "pending" | "paid" | "shipped" | "delivered";
type DiceValue = 1 | 2 | 3 | 4 | 5 | 6;

let theme: Theme = "dark";
theme = "blue";
// ❌ Error: Type '"blue"' is not assignable to type 'Theme'.

interface Order {
  id: number;
  status: OrderStatus;
}

const order: Order = { id: 1, status: "paid" }; // ✅ VS Code підказує всі варіанти
```

Literal types замінюють «магічні рядки»: одруківка `"shiped"` тепер — помилка компіляції, а не баг у продакшні.

> 💡 Згадайте з уроку 01: `const appName = "Weather"` має тип `"Weather"` — це теж literal type. А `let` отримує ширший тип `string`.

### Типізуємо масив об'єктів з реального API

Візьмемо публічний тестовий API [JSONPlaceholder](https://jsonplaceholder.typicode.com/users). Відкрийте посилання в браузері — один елемент виглядає так:

```json
{
  "id": 1,
  "name": "Leanne Graham",
  "username": "Bret",
  "email": "Sincere@april.biz",
  "address": {
    "street": "Kulas Light",
    "suite": "Apt. 556",
    "city": "Gwenborough",
    "zipcode": "92998-3874",
    "geo": { "lat": "-37.3159", "lng": "81.1496" }
  },
  "phone": "1-770-736-8031 x56442",
  "website": "hildegard.org",
  "company": {
    "name": "Romaguera-Crona",
    "catchPhrase": "Multi-layered client-server neural-net",
    "bs": "harness real-time e-markets"
  }
}
```

Описуємо типи **знизу вгору** — від найглибших вкладених об'єктів:

```ts
interface Geo {
  lat: string; // увага: у цьому API координати — рядки!
  lng: string;
}

interface Address {
  street: string;
  suite: string;
  city: string;
  zipcode: string;
  geo: Geo;
}

interface Company {
  name: string;
  catchPhrase: string;
  bs: string;
}

interface User {
  id: number;
  name: string;
  username: string;
  email: string;
  address: Address;
  phone: string;
  website: string;
  company: Company;
}
```

Тепер завантажуємо список і працюємо з ним з повними підказками:

```ts
async function fetchUsers(): Promise<User[]> {
  const response = await fetch("https://jsonplaceholder.typicode.com/users");
  if (!response.ok) {
    throw new Error(`HTTP ${response.status}`);
  }
  // response.json() повертає Promise<any> — кажемо TS, що там User[]
  const users = (await response.json()) as User[];
  return users;
}

const users = await fetchUsers(); // top-level await працює в ES-модулях
const cities = users.map((u) => u.address.city);
console.log(cities.slice(0, 3)); // [ 'Gwenborough', 'Wisokyburgh', 'McKenziehaven' ]

const bizUsers = users.filter((u) => u.email.endsWith(".biz"));
console.log(bizUsers.length); // кількість користувачів з email у домені .biz
```

`Promise<User[]>` — «проміс, який поверне масив користувачів». Кутові дужки `<>` — це generics, детально в уроці 04.

> ⚠️ `as User[]` — це **type assertion**: ви *обіцяєте* TS, що дані мають такий вигляд. TS це **не перевіряє** під час виконання! Якщо бекенд змінить формат, помилка виникне вже в коді. У великих проєктах відповіді валідують бібліотеками на зразок Zod — поки що достатньо знати про цей ризик.

> 💡 Не обов'язково описувати **всі** поля API — лише ті, які ви реально використовуєте. Менше полів — менше підтримки.

## 🛠 Практика в класі

### Завдання 1. Картка товару

Опишіть `interface Product` для інтернет-магазину: `id` (тільки читання), `title`, `price`, `category` (одне з: `"electronics"`, `"clothes"`, `"books"`), `inStock` (boolean), `rating` (необов'язкове число). Створіть масив з 3 товарів і функцію `formatProduct(p: Product): string`.

**Очікуваний результат:**

```
Навушники — 1299 грн (electronics) ★4.5
Футболка — 450 грн (clothes) ★ немає оцінок
```

<details><summary>Рішення</summary>

```ts
type Category = "electronics" | "clothes" | "books";

interface Product {
  readonly id: number;
  title: string;
  price: number;
  category: Category;
  inStock: boolean;
  rating?: number;
}

const products: Product[] = [
  { id: 1, title: "Навушники", price: 1299, category: "electronics", inStock: true, rating: 4.5 },
  { id: 2, title: "Футболка", price: 450, category: "clothes", inStock: true },
  { id: 3, title: "Книга «TS для всіх»", price: 380, category: "books", inStock: false, rating: 4.9 },
];

function formatProduct(p: Product): string {
  const stars = p.rating !== undefined ? `★${p.rating}` : "★ немає оцінок";
  return `${p.title} — ${p.price} грн (${p.category}) ${stars}`;
}

products.forEach((p) => console.log(formatProduct(p)));
```

</details>

### Завдання 2. Ієрархія через `extends` і `&`

Опишіть `BaseEntity` (`id`, `createdAt`). Через `extends` створіть `interface Post` (`title`, `body`, `authorId`). Через `type` та `&` створіть `PostWithAuthor` = `Post` + поле `author: { name: string }`. Напишіть функцію `printPost(post: PostWithAuthor)`.

<details><summary>Рішення</summary>

```ts
interface BaseEntity {
  readonly id: number;
  createdAt: string;
}

interface Post extends BaseEntity {
  title: string;
  body: string;
  authorId: number;
}

type PostWithAuthor = Post & { author: { name: string } };

function printPost(post: PostWithAuthor): void {
  console.log(`«${post.title}» від ${post.author.name} (${post.createdAt})`);
}

printPost({
  id: 1,
  createdAt: "2026-10-03",
  title: "Мій перший пост",
  body: "Вчу TypeScript",
  authorId: 7,
  author: { name: "Олена" },
});
// «Мій перший пост» від Олена (2026-10-03)
```

</details>

### Завдання 3. Типізація API: todos

Відкрийте [https://jsonplaceholder.typicode.com/todos](https://jsonplaceholder.typicode.com/todos). Опишіть `interface Todo` за реальною формою даних, напишіть `fetchTodos(): Promise<Todo[]>` і виведіть: загальну кількість задач, кількість виконаних і заголовки перших 3 невиконаних задач користувача з `userId === 1`.

<details><summary>Рішення</summary>

```ts
interface Todo {
  userId: number;
  id: number;
  title: string;
  completed: boolean;
}

async function fetchTodos(): Promise<Todo[]> {
  const res = await fetch("https://jsonplaceholder.typicode.com/todos");
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return (await res.json()) as Todo[];
}

const todos = await fetchTodos();
const done = todos.filter((t) => t.completed);
const firstOpen = todos
  .filter((t) => t.userId === 1 && !t.completed)
  .slice(0, 3)
  .map((t) => t.title);

console.log(`Всього: ${todos.length}`);   // Всього: 200
console.log(`Виконано: ${done.length}`);
console.log(firstOpen);
```

</details>

## ❌ Типові помилки початківців

| Помилка | Чому | Як правильно |
|---|---|---|
| Копіюють тип об'єкта в кожну функцію | Дублювання, легко розсинхронізувати | Винести в `interface`/`type` з іменем |
| Намагаються зробити union через `interface` | `interface` описує лише об'єкти | `type Status = "a" \| "b"` |
| Звертаються до optional-поля без перевірки: `p.rating.toFixed()` | Поле може бути `undefined` | `p.rating?.toFixed(1)` або `p.rating ?? 0` |
| Плутають `\|` і `&` | Union — «або», intersection — «і» | Перед використанням проговорити: «це або те, або інше?» |
| Пишуть `status: string` замість literal union | Втрачається захист від одруківок | `status: "pending" \| "paid"` |
| Вважають, що `as User[]` перевіряє дані | Assertion — лише обіцянка компілятору | Розуміти ризик; за потреби валідувати дані |
| Описують поля API «на око», не подивившись відповідь | Помилки на кшталт `lat: number` замість `string` | Відкрити реальну відповідь у браузері/DevTools → Network |
| Іменують типи з малої літери (`user`) | Плутанина зі змінними | PascalCase: `User`, `OrderStatus` |

## 🏠 Домашнє завдання (~4 год)

Продовжуйте працювати в репозиторії з уроку 01 (або створіть `ts-types-homework`). Нова гілка `homework-02`, здача — Pull Request з описом виконаного.

### 1. Базовий — «Бібліотека» (≈1 год)

Файл `src/library.ts`. Опишіть `interface Book` (`readonly isbn`, `title`, `author`, `year`, `genre` — literal union з 4 жанрів, `rating?`). Створіть масив з 5 книг і функції: `getBooksByGenre`, `getAverageRating` (книги без рейтингу не враховувати), `formatBook`.

### 2. Базовий — «Користувачі та ролі» (≈45 хв)

Файл `src/roles.ts`. `interface User` → `interface Admin extends User` (додати `permissions: string[]`). `type Role = "guest" | "user" | "admin"`. Функція `describe(user: User & { role: Role }): string`.

### 3. Середній — «Погода з API» (≈1.5 год)

Файл `src/weather.ts`. Використайте безкоштовний API без ключа [Open-Meteo](https://open-meteo.com/en/docs), наприклад:
`https://api.open-meteo.com/v1/forecast?latitude=50.45&longitude=30.52&current=temperature_2m,wind_speed_10m`.
Відкрийте відповідь у браузері, опишіть інтерфейси для **тих полів, які використовуєте** (мінімум: `latitude`, `longitude`, об'єкт `current` з `time`, `temperature_2m`, `wind_speed_10m`, об'єкт `current_units`). Напишіть `fetchWeather(lat: number, lon: number): Promise<WeatherResponse>` і виведіть погоду для 3 міст України.

### 4. ⭐ Просунутий — «Каталог з DummyJSON» (≈45 хв)

Подивіться відповідь [https://dummyjson.com/products?limit=5](https://dummyjson.com/products?limit=5). Опишіть `interface ProductsResponse` (обгортка з `products`, `total`, `skip`, `limit`) і `interface Product` (мінімум 8 полів, включно з масивом `tags` і вкладеним масивом `reviews`). Виведіть назви товарів з рейтингом вище 4 і середню кількість відгуків. У README поясніть, чому обрали `interface` чи `type`.

### Критерії оцінювання

| Критерій | Бали |
|---|:---:|
| Здано через PR з гілки `homework-02`, `npm run build` без помилок | 10 |
| Завдання 1: interface з optional/readonly, literal union, коректні функції | 25 |
| Завдання 2: `extends`, intersection, literal types | 20 |
| Завдання 3: типи відповідають реальному API, обробка `!response.ok` | 25 |
| Завдання 4: вкладені типи, масиви об'єктів, пояснення в README | 15 |
| Без `any`, PascalCase для типів, читабельний код | 5 |
| **Разом** | **100** |

## ❓ Питання для самоперевірки

1. Навіщо давати типу об'єкта ім'я через `interface` чи `type`?
2. Що означає `?` після назви властивості та який тип має таке поле?
3. Назвіть дві речі, які вміє `type`, але не вміє `interface`, і одну навпаки.
4. Чим union (`A | B`) відрізняється від intersection (`A & B`)?
5. Що таке literal type? Наведіть приклад з реального застосунку.
6. Чому `readonly` не захищає об'єкт під час виконання програми?
7. Що робить `as User[]` і чим це небезпечно?
8. Чому з union `string | number` не можна одразу викликати `.toUpperCase()`?

<details><summary>Відповіді (для викладача)</summary>

1. Щоб не дублювати опис, мати одне джерело правди і зрозумілі назви в коді та підказках.
2. Властивість необов'язкова; її тип — `T | undefined`, тому перед використанням потрібна перевірка або `??` / `?.`.
3. `type` вміє union і tuple/literal/примітивні аліаси; `interface` підтримує declaration merging.
4. Union — значення одного з типів (доступні лише спільні поля); intersection — значення, що одночасно відповідає всім типам (доступні всі поля).
5. Тип, що є конкретним значенням: `"pending" | "paid" | "shipped"` для статусу замовлення, `"light" | "dark"` для теми.
6. Типи існують лише під час компіляції; у JS-коді після компіляції `readonly` немає.
7. Це type assertion — каже компілятору вважати значення `User[]` без перевірки. Якщо дані інші, помилка проявиться під час виконання.
8. TS дозволяє лише операції, спільні для всіх варіантів union; у `number` немає `toUpperCase`. Спочатку треба звузити тип (`typeof`).

</details>

## 📚 Корисні ресурси

- [TypeScript Handbook — Object Types](https://www.typescriptlang.org/docs/handbook/2/objects.html)
- [TypeScript Handbook — Everyday Types (union, type aliases, interfaces)](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html)
- [TypeScript Handbook — Differences Between Type Aliases and Interfaces](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#differences-between-type-aliases-and-interfaces)
- [JSONPlaceholder — безкоштовний тестовий API](https://jsonplaceholder.typicode.com/)
- [DummyJSON — тестові дані для магазину](https://dummyjson.com/)
- [Open-Meteo — безкоштовний погодний API](https://open-meteo.com/en/docs)

**Наступний урок:** [03-functions-narrowing.md](03-functions-narrowing.md) — Функції в TS, narrowing, type guards
