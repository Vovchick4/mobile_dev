# Урок 08. Об'єкти, деструктуризація, spread/rest, JSON

> **Модуль 1. Фундамент JavaScript та Git** · Аудиторно: 2 год · Самостійно: 4 год

## 🎯 Мета уроку

Навчитися описувати реальні сутності (користувач, товар, задача) за допомогою об'єктів, зручно діставати з них дані через деструктуризацію, безпечно копіювати їх через spread і передавати дані у форматі JSON — так, як це роблять у кожному фронтенд-застосунку.

**Після уроку студент зможе:**

- створювати об'єкти, читати, додавати, змінювати та видаляти їхні властивості;
- обходити об'єкт через `Object.keys` / `Object.values` / `Object.entries`;
- застосовувати деструктуризацію об'єктів і масивів, зокрема в параметрах функцій;
- використовувати spread і rest для копіювання та об'єднання даних;
- пояснити різницю між копією та посиланням (reference) і уникати випадкових мутацій;
- перетворювати дані в JSON і назад через `JSON.stringify` / `JSON.parse`.

## 📋 Передумови

- Урок 06: функції, параметри, arrow functions.
- Урок 07: `map`, `filter`, `find`, `reduce` — ми застосуємо їх до масивів об'єктів.
- Node.js LTS або консоль браузера.

## ⏱ План заняття (для викладача)

| Час | Етап | Що робимо |
|---|---|---|
| 0:00–0:05 | Розминка | Згадуємо «каталог товарів» з уроку 07: що ми вже знаємо про об'єкти |
| 0:05–0:30 | Теорія | Літерали об'єктів, доступ, додавання/видалення, методи, вкладені об'єкти |
| 0:30–0:40 | Теорія | `Object.keys` / `values` / `entries` |
| 0:40–0:55 | Практика 1 | Профіль користувача |
| 0:55–1:20 | Теорія | Деструктуризація, spread/rest, копія vs посилання |
| 1:20–1:30 | Теорія | JSON: `stringify` / `parse` |
| 1:30–1:55 | Практика 2–3 | Оновлення todo без мутації, збереження налаштувань у JSON |
| 1:55–2:00 | Підсумки | Питання, пояснення домашнього завдання |

## 📖 Теорія

### 1. Що таке об'єкт

Масив — це впорядкований список («перший, другий, третій»). А **об'єкт** — це набір **іменованих** даних, як анкета: «Ім'я: Олена», «Вік: 21», «Місто: Львів». Кожен рядок анкети — це **властивість** (property): пара **ключ: значення**.

```js
const user = {
  name: 'Олена',
  age: 21,
  city: 'Львів',
  isStudent: true,
  skills: ['HTML', 'CSS', 'JS'], // значенням може бути масив
};

console.log(user); // { name: 'Олена', age: 21, city: 'Львів', isStudent: true, skills: [ 'HTML', 'CSS', 'JS' ] }
console.log(typeof user); // object
```

Запис `{ ... }` називається **літералом об'єкта** (object literal). Ключі — це рядки (лапки можна не писати, якщо ключ — коректне ім'я змінної), значення — будь-що.

**Shorthand properties** — якщо змінна має таке саме ім'я, як ключ, можна писати коротко:

```js
const title = 'Купити хліб';
const done = false;

const todo = { title, done }; // те саме, що { title: title, done: done }
console.log(todo); // { title: 'Купити хліб', done: false }
```

### 2. Доступ до властивостей

Є два способи: **через крапку** і **через квадратні дужки**.

```js
const product = { title: 'Ноутбук', price: 30000, 'in-stock': true };

console.log(product.title);      // Ноутбук
console.log(product['price']);   // 30000
console.log(product['in-stock']); // true — через крапку так не можна (є дефіс)

// Квадратні дужки потрібні, коли ключ лежить у змінній
const field = 'price';
console.log(product[field]); // 30000
console.log(product.field);  // undefined — шукає ключ з назвою "field"!

// Неіснуюча властивість — це undefined, а не помилка
console.log(product.color); // undefined
```

Для вкладених даних, яких може не бути, є **optional chaining** `?.`:

```js
const order = { id: 1, delivery: null };
console.log(order.delivery?.address); // undefined (без помилки)
// console.log(order.delivery.address); // TypeError: Cannot read properties of null
```

### 3. Додавання, зміна, видалення

```js
const user = { name: 'Тарас' };

user.age = 25;           // додати
user.name = 'Тарас К.';  // змінити
user['e-mail'] = 'taras@mail.com';
console.log(user); // { name: 'Тарас К.', age: 25, 'e-mail': 'taras@mail.com' }

delete user['e-mail'];   // видалити
console.log(user); // { name: 'Тарас К.', age: 25 }

// Перевірити, чи є властивість
console.log('age' in user);            // true
console.log(Object.hasOwn(user, 'city')); // false
```

> ⚠️ `const` забороняє **перепризначити змінну** (`user = {}` → помилка), але **не забороняє змінювати вміст** об'єкта. `const` — це «ця коробка завжди та сама», а не «вміст коробки заморожений».

### 4. Методи — функції всередині об'єкта

Властивість, значенням якої є функція, називається **методом**. Ви вже користувались методами: `console.log`, `array.map` — це саме вони.

```js
const counter = {
  value: 0,
  // скорочений запис методу
  increment() {
    this.value += 1; // this — «цей об'єкт», тобто counter
  },
  print() {
    console.log(`Лічильник: ${this.value}`);
  },
};

counter.increment();
counter.increment();
counter.print(); // Лічильник: 2
```

> 💡 Поки що запам'ятайте: всередині методу, викликаного як `obj.method()`, `this` вказує на `obj`. Підводні камені `this` детально розберемо в уроці 14.

### 5. Вкладені об'єкти

Реальні дані майже завжди вкладені — як відповідь сервера погоди:

```js
const weather = {
  city: 'Київ',
  current: {
    temp: 18,
    condition: 'хмарно',
    wind: { speed: 5, direction: 'пн-зх' },
  },
  forecast: [
    { day: 'Сб', temp: 20 },
    { day: 'Нд', temp: 16 },
  ],
};

console.log(weather.current.temp);           // 18
console.log(weather.current.wind.speed);     // 5
console.log(weather.forecast[1].day);        // Нд
console.log(weather.forecast.map((d) => d.temp)); // [ 20, 16 ]
```

### 6. `Object.keys`, `Object.values`, `Object.entries`

Ці функції перетворюють об'єкт на **масив** — а з масивами ми вже вміємо працювати.

```js
const scores = { math: 90, english: 75, history: 82 };

console.log(Object.keys(scores));   // [ 'math', 'english', 'history' ]
console.log(Object.values(scores)); // [ 90, 75, 82 ]
console.log(Object.entries(scores));
// [ [ 'math', 90 ], [ 'english', 75 ], [ 'history', 82 ] ]

// Кількість властивостей
console.log(Object.keys(scores).length); // 3

// Середній бал
const values = Object.values(scores);
const avg = values.reduce((acc, n) => acc + n, 0) / values.length;
console.log(Math.round(avg)); // 82

// Обхід пар «ключ — значення»
for (const [subject, score] of Object.entries(scores)) {
  console.log(`${subject}: ${score}`);
}
// math: 90
// english: 75
// history: 82
```

`Object.fromEntries` робить зворотне — з масиву пар збирає об'єкт:

```js
const prices = { bread: 30, milk: 45, cheese: 120 };

// Підняти всі ціни на 10%
const newPrices = Object.fromEntries(
  Object.entries(prices).map(([item, price]) => [item, Math.round(price * 1.1)])
);
console.log(newPrices); // { bread: 33, milk: 50, cheese: 132 }
```

### 7. Деструктуризація об'єктів

**Деструктуризація** (destructuring) — це спосіб «розпакувати» значення з об'єкта у змінні одним рядком. Як розпакувати посилку: дістали те, що потрібно, і назвали як зручно.

```js
const user = { name: 'Ірина', age: 23, city: 'Одеса' };

// Замість трьох рядків:
// const name = user.name; const age = user.age; ...
const { name, age } = user;
console.log(name, age); // Ірина 23

// Перейменування
const { city: hometown } = user;
console.log(hometown); // Одеса

// Значення за замовчуванням (якщо властивості немає)
const { role = 'student' } = user;
console.log(role); // student

// Вкладена деструктуризація
const weather = { current: { temp: 18, condition: 'хмарно' } };
const { current: { temp } } = weather;
console.log(temp); // 18
```

Особливо зручно деструктуризувати **параметри функції** — саме так у React отримують props:

```js
function formatProduct({ title, price, currency = 'грн' }) {
  return `${title}: ${price} ${currency}`;
}

console.log(formatProduct({ title: 'Мишка', price: 450 })); // Мишка: 450 грн

const products = [
  { title: 'Мишка', price: 450 },
  { title: 'Монітор', price: 7000 },
];
console.log(products.map(({ title }) => title)); // [ 'Мишка', 'Монітор' ]
```

### 8. Деструктуризація масивів

Для масивів важливий **порядок**, а не імена:

```js
const rgb = [255, 128, 0];
const [red, green, blue] = rgb;
console.log(red, green, blue); // 255 128 0

// Пропустити елемент
const [first, , third] = ['🥇', '🥈', '🥉'];
console.log(first, third); // 🥇 🥉

// Значення за замовчуванням
const [a = 1, b = 2] = [10];
console.log(a, b); // 10 2

// Обмін значень змінних без тимчасової змінної
let x = 1;
let y = 2;
[x, y] = [y, x];
console.log(x, y); // 2 1
```

> 💡 У React хук `useState` повертає масив з двох елементів, і ви писатимете `const [count, setCount] = useState(0);` — це деструктуризація масиву.

### 9. Spread `...` — «розгорнути»

**Spread** розкладає масив або об'єкт на окремі елементи. Аналогія: висипати вміст однієї коробки в іншу.

```js
// Масиви
const fruits = ['яблуко', 'груша'];
const veggies = ['морква'];
const basket = [...fruits, ...veggies, 'хліб'];
console.log(basket); // [ 'яблуко', 'груша', 'морква', 'хліб' ]

const nums = [5, 1, 9];
console.log(Math.max(...nums)); // 9

// Об'єкти
const defaults = { theme: 'light', lang: 'uk', notifications: true };
const userSettings = { theme: 'dark' };

const settings = { ...defaults, ...userSettings };
console.log(settings); // { theme: 'dark', lang: 'uk', notifications: true }
// Пізніші властивості перезаписують попередні!

// Копія з оновленням одного поля — головний патерн у React
const todo = { id: 1, title: 'Вивчити spread', done: false };
const doneTodo = { ...todo, done: true };
console.log(doneTodo); // { id: 1, title: 'Вивчити spread', done: true }
console.log(todo.done); // false — оригінал не змінився
```

### 10. Rest `...` — «зібрати решту»

Ті самі три крапки, але з протилежним змістом: **збирають** решту елементів в один масив чи об'єкт. Rest завжди стоїть **останнім**.

```js
// Rest у деструктуризації масиву
const [winner, ...others] = ['Олена', 'Тарас', 'Ірина'];
console.log(winner); // Олена
console.log(others); // [ 'Тарас', 'Ірина' ]

// Rest у деструктуризації об'єкта — «все, крім password»
const account = { login: 'olena', password: 'qwerty', email: 'o@mail.com' };
const { password, ...publicData } = account;
console.log(publicData); // { login: 'olena', email: 'o@mail.com' }

// Rest-параметри функції — будь-яка кількість аргументів
function sum(...numbers) {
  return numbers.reduce((acc, n) => acc + n, 0);
}
console.log(sum(1, 2));       // 3
console.log(sum(5, 10, 15, 20)); // 50
```

> 💡 Як розрізнити: `...` **праворуч** від `=` або у виклику функції — spread (розгортає). `...` **ліворуч** від `=` або в оголошенні параметрів — rest (збирає).

### 11. Копія чи посилання (reference)?

Це **найважливіша** тема уроку. Примітиви (числа, рядки, boolean) копіюються за значенням. А об'єкти й масиви змінна **не містить** — вона зберігає **посилання** на них, як адресу будинку.

```js
// Примітиви — копія
let a = 5;
let b = a;
b = 10;
console.log(a); // 5

// Об'єкти — посилання
const original = { name: 'Олена' };
const link = original;       // скопіювали АДРЕСУ, а не будинок
link.name = 'Марія';
console.log(original.name);  // Марія 😱

// Порівняння теж за посиланням
console.log({ a: 1 } === { a: 1 }); // false — два різні «будинки»
console.log(original === link);     // true — одна адреса
```

**Поверхнева копія (shallow copy)** через spread копіює лише перший рівень:

```js
const user = { name: 'Тарас', address: { city: 'Київ' } };

const copy = { ...user };
copy.name = 'Остап';
copy.address.city = 'Львів';

console.log(user.name);         // Тарас — перший рівень скопійовано
console.log(user.address.city); // Львів 😱 — вкладений об'єкт спільний!
```

**Глибока копія (deep copy)** — через вбудовану функцію `structuredClone`:

```js
const user2 = { name: 'Тарас', address: { city: 'Київ' } };
const deep = structuredClone(user2);
deep.address.city = 'Львів';
console.log(user2.address.city); // Київ ✅
```

Або оновлюйте вкладений об'єкт теж через spread:

```js
const moved = { ...user2, address: { ...user2.address, city: 'Харків' } };
console.log(moved.address.city); // Харків
console.log(user2.address.city); // Київ
```

| Спосіб | Глибина | Коли використовувати |
|---|---|---|
| `const b = a` | без копії (посилання) | коли справді потрібен той самий об'єкт |
| `{ ...obj }`, `[...arr]` | поверхнева | плоскі дані, оновлення одного поля |
| `structuredClone(obj)` | глибока | вкладені дані, які треба повністю «відв'язати» |

### 12. JSON

**JSON** (JavaScript Object Notation) — текстовий формат для обміну даними. Сервери відповідають у JSON, налаштування зберігають у JSON, файл `package.json` — теж JSON. Схоже на об'єкт JS, але суворіше: ключі й рядки — **лише в подвійних лапках**, без коментарів, без функцій і `undefined`.

```js
const settings = { theme: 'dark', fontSize: 16, favorites: [3, 7] };

// Об'єкт → рядок JSON
const json = JSON.stringify(settings);
console.log(json);        // {"theme":"dark","fontSize":16,"favorites":[3,7]}
console.log(typeof json); // string

// Гарне форматування з відступом 2 пробіли
console.log(JSON.stringify(settings, null, 2));
// {
//   "theme": "dark",
//   "fontSize": 16,
//   "favorites": [
//     3,
//     7
//   ]
// }

// Рядок JSON → об'єкт
const parsed = JSON.parse(json);
console.log(parsed.theme); // dark
```

Що губиться при `stringify`:

```js
const data = {
  name: 'Олена',
  sayHi() {},           // функції — зникають
  middleName: undefined, // undefined — зникає
  createdAt: new Date('2026-01-15T10:00:00Z'), // дата → рядок
};
console.log(JSON.stringify(data));
// {"name":"Олена","createdAt":"2026-01-15T10:00:00.000Z"}
```

Некоректний JSON викликає помилку — тому `JSON.parse` для «чужих» даних обгортають у `try...catch`:

```js
try {
  JSON.parse("{ name: 'Олена' }"); // одинарні лапки та ключ без лапок — невалідний JSON
} catch (error) {
  console.log('Помилка розбору JSON:', error.name); // Помилка розбору JSON: SyntaxError
}
```

> 💡 У браузері `localStorage` зберігає лише рядки, тому дані зберігають так: `localStorage.setItem('settings', JSON.stringify(settings))`, а читають — `JSON.parse(localStorage.getItem('settings'))`.

### 13. Масиви об'єктів: CRUD без мутацій

Об'єднуємо все: список задач, у якому ми додаємо, оновлюємо та видаляємо елементи, **не змінюючи** оригінальний масив (так працюють зі станом у React).

```js
let todos = [
  { id: 1, title: 'Вивчити об\'єкти', done: true },
  { id: 2, title: 'Зробити ДЗ', done: false },
];

// Create — додати
todos = [...todos, { id: 3, title: 'Відпочити', done: false }];

// Update — позначити задачу 2 виконаною
todos = todos.map((t) => (t.id === 2 ? { ...t, done: true } : t));

// Delete — видалити задачу 1
todos = todos.filter((t) => t.id !== 1);

// Read — вивести
todos.forEach(({ id, title, done }) => {
  console.log(`${done ? '✅' : '⬜'} #${id} ${title}`);
});
// ✅ #2 Зробити ДЗ
// ⬜ #3 Відпочити
```

## 🛠 Практика в класі

### Завдання 1. Профіль користувача

1. Створіть об'єкт `profile` з полями `firstName`, `lastName`, `age`, `email`, `skills` (масив).
2. Додайте поле `city`, змініть `age` на +1, видаліть `email`.
3. Додайте метод `getFullName()`, який повертає повне ім'я.
4. Виведіть усі пари «ключ: значення», крім методу (підказка: `typeof value !== 'function'`).

Очікуваний результат (з вашими даними):

```
Олена Коваль
firstName: Олена
lastName: Коваль
age: 22
skills: HTML,CSS,JS
city: Дніпро
```

<details><summary>Рішення</summary>

```js
const profile = {
  firstName: 'Олена',
  lastName: 'Коваль',
  age: 21,
  email: 'olena@mail.com',
  skills: ['HTML', 'CSS', 'JS'],
};

profile.city = 'Дніпро';
profile.age += 1;
delete profile.email;

profile.getFullName = function () {
  return `${this.firstName} ${this.lastName}`;
};

console.log(profile.getFullName());

for (const [key, value] of Object.entries(profile)) {
  if (typeof value !== 'function') {
    console.log(`${key}: ${value}`);
  }
}
```

</details>

### Завдання 2. Оновлення без мутацій

Напишіть функції, які **не змінюють** вхідні дані, а повертають нові:

- `toggleTodo(todos, id)` — інвертує `done` у задачі з потрібним `id`;
- `renameTodo(todos, id, newTitle)` — змінює `title`;
- `removeDone(todos)` — видаляє всі виконані.

```js
const todos = [
  { id: 1, title: 'Купити молоко', done: false },
  { id: 2, title: 'Вивчити JSON', done: true },
];

const step1 = toggleTodo(todos, 1);
const step2 = renameTodo(step1, 1, 'Купити кефір');
const step3 = removeDone(step2);

console.log(step3);
console.log(todos[0]); // оригінал не змінився
```

Очікуваний результат:

```
[]
{ id: 1, title: 'Купити молоко', done: false }
```

<details><summary>Рішення</summary>

```js
const toggleTodo = (todos, id) =>
  todos.map((t) => (t.id === id ? { ...t, done: !t.done } : t));

const renameTodo = (todos, id, newTitle) =>
  todos.map((t) => (t.id === id ? { ...t, title: newTitle } : t));

const removeDone = (todos) => todos.filter((t) => !t.done);
```

Після `toggleTodo` обидві задачі виконані, тому `removeDone` повертає порожній масив.

</details>

### Завдання 3. Налаштування застосунку в JSON

1. Є рядок JSON з налаштуваннями, отриманий «із сервера».
2. Розберіть його, об'єднайте з налаштуваннями за замовчуванням (налаштування користувача мають пріоритет).
3. Деструктуризуйте `theme` і `lang`, виведіть їх.
4. Перетворіть результат назад у JSON з відступами.

```js
const defaults = { theme: 'light', lang: 'uk', fontSize: 14 };
const fromServer = '{"theme":"dark","fontSize":18}';
```

Очікуваний результат:

```
dark uk
{
  "theme": "dark",
  "lang": "uk",
  "fontSize": 18
}
```

<details><summary>Рішення</summary>

```js
const userSettings = JSON.parse(fromServer);
const settings = { ...defaults, ...userSettings };

const { theme, lang } = settings;
console.log(theme, lang);

console.log(JSON.stringify(settings, null, 2));
```

</details>

## ❌ Типові помилки початківців

| Помилка | Чому так стається | Як правильно |
|---|---|---|
| `obj.key` замість `obj[key]`, коли ключ у змінній | Через крапку шукається властивість з буквальною назвою `key` | `obj[key]` |
| «Скопіювали» об'єкт через `const b = a`, змінили `b` — змінився й `a` | Скопійовано посилання, а не об'єкт | `{ ...a }` або `structuredClone(a)` |
| Після `{ ...user }` змінили `copy.address.city` — змінився оригінал | Spread робить лише поверхневу копію | Копіюйте і вкладений рівень або використовуйте `structuredClone` |
| `{ a: 1 } === { a: 1 }` очікують `true` | Об'єкти порівнюються за посиланням | Порівнюйте конкретні властивості або `id` |
| `JSON.parse("{name: 'Олена'}")` → `SyntaxError` | У JSON ключі та рядки — лише в подвійних лапках | `'{"name":"Олена"}'`; «чужий» JSON парсити в `try...catch` |
| `{ ...userSettings, ...defaults }` — налаштування користувача «не застосовуються» | Пізніший spread перезаписує попередній | Defaults — першими, конкретні значення — останніми |
| `const { name } = user` дає `undefined` | Помилка в назві ключа (регістр, опечатка) | Деструктуризація шукає точну назву властивості |
| Думають, що `const` робить об'єкт незмінним | `const` забороняє лише перепризначення змінної | Не мутуйте дані без потреби; для «заморожування» існує `Object.freeze` |

## 🏠 Домашнє завдання (~4 год)

Створіть папку `homework-08`, кожне завдання — окремий файл, що запускається через `node`. Використовуйте деструктуризацію і spread там, де це доречно. Збережіть роботу — на уроці 10 вона потрапить на GitHub.

### Завдання 1 (базовий). Картка товару

1. Створіть об'єкт `phone` з полями: `brand`, `model`, `price`, `specs` (вкладений об'єкт: `ram`, `storage`, `color`), `tags` (масив).
2. Виведіть рядок `Samsung Galaxy A55, 8GB/256GB, 15999 грн` за допомогою деструктуризації (включно з вкладеною).
3. Виведіть кількість властивостей верхнього рівня і список ключів `specs`.
4. Створіть копію телефону з іншим кольором так, щоб оригінал не змінився. Доведіть це виводом.

### Завдання 2 (середній). Адресна книга

Масив контактів `{ id, name, phone, email, tags }` (мінімум 5). Напишіть функції без мутацій:
- `addContact(contacts, contact)`;
- `updateContact(contacts, id, changes)` — `changes` — об'єкт з довільними полями, що оновлюються (підказка: `{ ...c, ...changes }`);
- `deleteContact(contacts, id)`;
- `findByTag(contacts, tag)`;
- `toJSON(contacts)` і `fromJSON(json)` — серіалізація; `fromJSON` для невалідного рядка повертає `[]` і не «падає».

### Завдання 3 (середній). Статистика слів

Напишіть функцію `countWords(text)`, яка повертає об'єкт «слово → кількість» (без урахування регістру та розділових знаків). Потім через `Object.entries` + `toSorted` виведіть 5 найчастіших слів у форматі `слово — N`. Перевірте на абзаці тексту довжиною 50+ слів.

### Завдання 4 (⭐ просунутий). Глибоке порівняння та злиття

1. Напишіть функцію `isEqual(a, b)`, яка глибоко порівнює два значення (примітиви, масиви, вкладені об'єкти). `isEqual({ a: [1, { b: 2 }] }, { a: [1, { b: 2 }] })` → `true`.
2. Напишіть `deepMerge(target, source)`, яка повертає **новий** об'єкт, рекурсивно зливаючи вкладені об'єкти (масиви — замінюються). Покажіть на прикладі налаштувань `{ ui: { theme, fontSize }, notifications: { email, push } }`.
3. Поясніть у коментарі, чому `JSON.stringify(a) === JSON.stringify(b)` — не надійний спосіб порівняння (підказка: порядок ключів).

**Критерії оцінювання** (100 балів):

- [ ] Завдання 1: деструктуризація, копія без мутації доведена — 20 балів
- [ ] Завдання 2: усі 6 функцій працюють, без мутацій, `fromJSON` обробляє помилки — 30 балів
- [ ] Завдання 3: правильний підрахунок і сортування — 20 балів
- [ ] Завдання 4: `isEqual` і `deepMerge` коректні, пояснення є — 20 балів
- [ ] Якість коду: зрозумілі імена, `const` за замовчуванням, коментарі українською — 10 балів

## ❓ Питання для самоперевірки

1. Коли потрібно використовувати квадратні дужки замість крапки для доступу до властивості?
2. Чому можна змінити властивість об'єкта, оголошеного через `const`?
3. Що повертають `Object.keys`, `Object.values` і `Object.entries`?
4. Як при деструктуризації перейменувати змінну і задати значення за замовчуванням?
5. Чим spread відрізняється від rest? Наведіть по прикладу.
6. Що виведе код: `const a = { x: { y: 1 } }; const b = { ...a }; b.x.y = 2; console.log(a.x.y);`? Чому?
7. Як зробити глибоку копію об'єкта?
8. Які значення втрачаються при `JSON.stringify`?
9. Як оновити один елемент масиву об'єктів за `id`, не змінюючи оригінальний масив?

<details><summary>Відповіді (для викладача)</summary>

1. Коли ключ зберігається у змінній/обчислюється, або коли ключ не є коректним ідентифікатором (`'in-stock'`, `'first name'`).
2. `const` забороняє лише перепризначення змінної; сам об'єкт, на який вона посилається, змінювати можна.
3. Масив ключів, масив значень і масив пар `[ключ, значення]` відповідно.
4. `const { city: hometown = 'Київ' } = user;` — двокрапка перейменовує, `=` задає default.
5. Spread розгортає: `[...arr, 4]`, `{ ...obj, done: true }`. Rest збирає: `const [first, ...rest] = arr`, `function f(...args) {}`.
6. `2` — spread робить поверхневу копію, `b.x` і `a.x` посилаються на той самий вкладений об'єкт.
7. `structuredClone(obj)` (або вручну spread на кожному рівні).
8. Функції, `undefined`, `Symbol`; дати перетворюються на рядки.
9. `items.map((item) => (item.id === id ? { ...item, ...changes } : item))`.

</details>

## 📚 Корисні ресурси

- [javascript.info — Об'єкти (укр.)](https://uk.javascript.info/object)
- [javascript.info — Копіювання об'єктів, посилання (укр.)](https://uk.javascript.info/object-copy)
- [javascript.info — Деструктуруюче присвоєння (укр.)](https://uk.javascript.info/destructuring-assignment)
- [javascript.info — Залишкові параметри та оператор розширення (укр.)](https://uk.javascript.info/rest-parameters-spread)
- [javascript.info — JSON (укр.)](https://uk.javascript.info/json)
- [MDN — Working with objects](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Working_with_objects)
- [MDN — Destructuring assignment](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment)
- [MDN — structuredClone()](https://developer.mozilla.org/en-US/docs/Web/API/Window/structuredClone)
- [MDN — JSON](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON)

**Наступний урок:** [09-git-basics.md](09-git-basics.md) — Git: основи версіонування
