# Урок 07. Методи масивів: map, filter, reduce та інші

> **Модуль 1. Фундамент JavaScript та Git** · Аудиторно: 2 год · Самостійно: 4 год

## 🎯 Мета уроку

Навчитися обробляти масиви даних «по-сучасному» — декларативними методами `map`, `filter`, `reduce` та іншими, замість ручних циклів `for`. Саме так працюють зі списками в реальних застосунках і в React.

**Після уроку студент зможе:**

- пояснити, що таке **callback-функція** і як її отримують методи масивів;
- перетворювати масив за допомогою `map` і відбирати елементи за допомогою `filter`;
- шукати елементи через `find` / `findIndex` і перевіряти умови через `some` / `every`;
- рахувати підсумки (суму, середнє, групування) за допомогою `reduce`;
- правильно сортувати числа й рядки через `sort` з comparator та `toSorted`;
- будувати ланцюжки методів (**chaining**) для обробки реальних даних.

## 📋 Передумови

- Урок 05: створення масивів, індекси, `length`, `push`/`pop`, цикл `for...of`.
- Урок 06: оголошення функцій, параметри, `return`, **arrow functions** (`(a, b) => a + b`).
- Встановлений Node.js LTS (для запуску `node file.js`) або Chrome DevTools Console.

## ⏱ План заняття (для викладача)

| Час | Етап | Що робимо |
|---|---|---|
| 0:00–0:10 | Розминка | Повторюємо arrow functions; завдання «порахуй суму масиву циклом» — щоб потім порівняти з `reduce` |
| 0:10–0:35 | Теорія | Callback-функції, `forEach`, `map`, `filter`, мінімальний анонс об'єктів |
| 0:35–0:50 | Теорія | `find`, `findIndex`, `some`, `every` |
| 0:50–1:00 | Практика 1 | Todo-список: невиконані задачі, перевірки |
| 1:00–1:20 | Теорія | `reduce`: сума, кошик, підрахунок за категоріями |
| 1:20–1:35 | Теорія | `sort` з comparator, `toSorted`, chaining |
| 1:35–1:55 | Практика 2–3 | Кошик магазину, рейтинг студентів |
| 1:55–2:00 | Підсумки | Питання, пояснення домашнього завдання |

## 📖 Теорія

### 1. Callback — функція, яку ми передаємо іншій функції

Уявіть, що ви даєте кур'єру список адрес і **інструкцію**: «на кожній адресі зроби ось це». Кур'єр — це метод масиву, а інструкція — **callback-функція** (функція зворотного виклику). Метод сам проходить по масиву і викликає нашу функцію для кожного елемента.

```js
const numbers = [1, 2, 3];

// Функція-інструкція
const printDouble = (n) => console.log(n * 2);

// Передаємо її методу (без дужок! ми передаємо функцію, а не викликаємо її)
numbers.forEach(printDouble);
// 2
// 4
// 6
```

Найчастіше callback пишуть одразу всередині виклику:

```js
numbers.forEach((n) => console.log(n * 2));
```

Майже всі методи цього уроку передають у callback **три аргументи**:

| Параметр | Що це | Чи часто потрібен |
|---|---|---|
| `item` | поточний елемент | майже завжди |
| `index` | його індекс | іноді |
| `array` | весь масив | рідко |

```js
const fruits = ['яблуко', 'банан', 'вишня'];
fruits.forEach((fruit, index) => {
  console.log(`${index + 1}. ${fruit}`);
});
// 1. яблуко
// 2. банан
// 3. вишня
```

### 2. Міні-анонс: об'єкти в масивах

Реальні дані — це рідко масиви чисел. Частіше це **масиви об'єктів**: товари, користувачі, задачі. Детально об'єкти розберемо в [уроці 08](08-objects.md), а зараз достатньо знати дві речі:

```js
// Об'єкт — це набір пар «ключ: значення» у фігурних дужках
const product = { title: 'Навушники', price: 1200 };

// До значення звертаємось через крапку
console.log(product.title); // Навушники
console.log(product.price); // 1200
```

Далі в уроці ми будемо працювати з таким «каталогом магазину»:

```js
const products = [
  { id: 1, title: 'Навушники', price: 1200, category: 'audio', inStock: true },
  { id: 2, title: 'Мишка', price: 450, category: 'accessories', inStock: false },
  { id: 3, title: 'Клавіатура', price: 1800, category: 'accessories', inStock: true },
  { id: 4, title: 'Колонка', price: 2500, category: 'audio', inStock: true },
];
```

### 3. `forEach` — «зроби щось для кожного»

`forEach` просто викликає callback для кожного елемента і **нічого не повертає** (`undefined`).

```js
products.forEach((p) => {
  console.log(`${p.title}: ${p.price} грн`);
});
// Навушники: 1200 грн
// Мишка: 450 грн
// Клавіатура: 1800 грн
// Колонка: 2500 грн

const result = products.forEach((p) => p.price);
console.log(result); // undefined
```

> ⚠️ `forEach` не можна зупинити через `break`. Якщо треба вийти з циклу достроково — використовуйте `for...of` або методи `find` / `some`, які зупиняються самі.

### 4. `map` — перетворити кожен елемент

`map` створює **новий масив такої ж довжини**, де кожен елемент — результат callback. Аналогія: конвеєр, на якому кожну деталь фарбують — кількість деталей та сама, але вони змінились.

```js
const prices = [100, 250, 400];
const withVat = prices.map((price) => price * 1.2);
console.log(withVat); // [ 120, 300, 480 ]
console.log(prices);  // [ 100, 250, 400 ] — оригінал не змінився!

// Витягуємо лише назви товарів
const titles = products.map((p) => p.title);
console.log(titles); // [ 'Навушники', 'Мишка', 'Клавіатура', 'Колонка' ]

// Формуємо рядки для відображення
const labels = products.map((p, i) => `${i + 1}) ${p.title} — ${p.price} грн`);
console.log(labels[0]); // 1) Навушники — 1200 грн
```

Повернути з arrow function новий об'єкт можна, взявши його в круглі дужки:

```js
const shortList = products.map((p) => ({ name: p.title, cost: p.price }));
console.log(shortList[1]); // { name: 'Мишка', cost: 450 }
```

> 💡 У React ви будете постійно писати `items.map((item) => <li>...</li>)` — саме так список даних перетворюється на список елементів інтерфейсу.

### 5. `filter` — відібрати потрібне

`filter` повертає **новий масив** лише з тими елементами, для яких callback повернув `true` (або truthy-значення). Аналогія: сито.

```js
const ages = [12, 18, 25, 15, 40];
const adults = ages.filter((age) => age >= 18);
console.log(adults); // [ 18, 25, 40 ]

// Товари, які є в наявності
const available = products.filter((p) => p.inStock);
console.log(available.length); // 3

// Товари категорії audio дешевші за 2000
const cheapAudio = products.filter((p) => p.category === 'audio' && p.price < 2000);
console.log(cheapAudio.map((p) => p.title)); // [ 'Навушники' ]

// Якщо нічого не підійшло — порожній масив, а не помилка
console.log(products.filter((p) => p.price > 10000)); // []
```

> 💡 «Видалити» елемент із масиву в сучасному коді часто означає відфільтрувати його: `todos.filter((t) => t.id !== idToRemove)`.

### 6. `find` і `findIndex` — знайти один елемент

| Метод | Повертає, якщо знайшов | Повертає, якщо ні |
|---|---|---|
| `find` | **сам елемент** (перший, що підійшов) | `undefined` |
| `findIndex` | **індекс** елемента | `-1` |

```js
const keyboard = products.find((p) => p.id === 3);
console.log(keyboard.title); // Клавіатура

const missing = products.find((p) => p.id === 99);
console.log(missing); // undefined

console.log(products.findIndex((p) => p.title === 'Колонка')); // 3
console.log(products.findIndex((p) => p.title === 'Телевізор')); // -1
```

Різниця між `find` і `filter`: `find` зупиняється на **першому** збігу і повертає елемент, `filter` проходить увесь масив і повертає **масив**.

```js
console.log(products.find((p) => p.category === 'audio').title); // Навушники
console.log(products.filter((p) => p.category === 'audio').length); // 2
```

> 💡 Є також `findLast` і `findLastIndex` (ES2023) — шукають з кінця масиву.

> ⚠️ Перед тим як читати властивість знайденого елемента, перевірте, що він знайшовся: `missing.title` викине `TypeError: Cannot read properties of undefined`.

### 7. `some` і `every` — перевірки «так / ні»

- `some` — «чи є **хоча б один** елемент, що підходить?»
- `every` — «чи **всі** елементи підходять?»

Обидва повертають `true` або `false`.

```js
const hasOutOfStock = products.some((p) => !p.inStock);
console.log(hasOutOfStock); // true — мишки немає в наявності

const allPositivePrices = products.every((p) => p.price > 0);
console.log(allPositivePrices); // true

const allAudio = products.every((p) => p.category === 'audio');
console.log(allAudio); // false

// Валідація форми: чи всі поля заповнені?
const fields = ['Олена', 'olena@mail.com', ''];
console.log(fields.every((value) => value.trim() !== '')); // false
```

> ⚠️ Для порожнього масиву `[].some(...)` завжди `false`, а `[].every(...)` завжди `true` («усі нуль елементів підходять»). Пам'ятайте про це, коли перевіряєте, наприклад, «чи всі задачі виконані» у порожньому списку.

### 8. `reduce` — згорнути масив в одне значення

`reduce` — найпотужніший і найскладніший метод. Він проходить масив і **накопичує** результат. Аналогія: скарбничка. На початку в ній `0` (початкове значення), на кожному кроці ми кидаємо туди ще щось.

```js
const nums = [1, 2, 3, 4];

const sum = nums.reduce((acc, n) => acc + n, 0);
//                       ↑    ↑        ↑
//            накопичувач  елемент   початкове значення acc
console.log(sum); // 10
```

Як це працює крок за кроком:

| Крок | `acc` | `n` | Повертаємо `acc + n` |
|---|---|---|---|
| 1 | 0 | 1 | 1 |
| 2 | 1 | 2 | 3 |
| 3 | 3 | 3 | 6 |
| 4 | 6 | 4 | 10 |

**Підсумок кошика** — класичне завдання інтернет-магазину:

```js
const cart = [
  { title: 'Навушники', price: 1200, qty: 1 },
  { title: 'Кабель USB-C', price: 150, qty: 3 },
  { title: 'Чохол', price: 300, qty: 2 },
];

const total = cart.reduce((acc, item) => acc + item.price * item.qty, 0);
console.log(`До сплати: ${total} грн`); // До сплати: 2250 грн

const itemsCount = cart.reduce((acc, item) => acc + item.qty, 0);
console.log(itemsCount); // 6
```

**Пошук максимуму:**

```js
const mostExpensive = products.reduce((max, p) => (p.price > max.price ? p : max));
console.log(mostExpensive.title); // Колонка
```

Тут ми не передали початкове значення — тоді `acc` на першому кроці дорівнює першому елементу масиву.

**Підрахунок за категоріями** — накопичувачем може бути навіть об'єкт:

```js
const countByCategory = products.reduce((acc, p) => {
  acc[p.category] = (acc[p.category] ?? 0) + 1;
  return acc; // не забуваємо повертати накопичувач!
}, {});

console.log(countByCategory); // { audio: 2, accessories: 2 }
```

> ⚠️ Завжди передавайте початкове значення, якщо масив може бути порожнім: `[].reduce((a, b) => a + b)` викине `TypeError: Reduce of empty array with no initial value`, а `[].reduce((a, b) => a + b, 0)` поверне `0`.

> 💡 Якщо задачу можна розв'язати через `map` / `filter` / `find` — краще так: їх легше читати. `reduce` — для підсумків і «згортання».

### 9. `sort` — сортування з comparator

Без аргументів `sort` порівнює елементи **як рядки**. З числами це дає сюрприз:

```js
const values = [10, 1, 5, 100];
values.sort();
console.log(values); // [ 1, 10, 100, 5 ] — бо '100' < '5' як рядки!
```

Щоб сортувати правильно, передаємо **comparator** — функцію `(a, b) => число`:

| Comparator повертає | Що відбувається |
|---|---|
| від'ємне число | `a` стає перед `b` |
| додатне число | `b` стає перед `a` |
| `0` | порядок не змінюється |

```js
const scores = [10, 1, 5, 100];
scores.sort((a, b) => a - b); // за зростанням
console.log(scores); // [ 1, 5, 10, 100 ]

scores.sort((a, b) => b - a); // за спаданням
console.log(scores); // [ 100, 10, 5, 1 ]
```

Рядки (особливо українські) порівнюємо через `localeCompare`:

```js
const names = ['Яна', 'богдан', 'Андрій', 'Ірина'];
names.sort((a, b) => a.localeCompare(b, 'uk'));
console.log(names); // [ 'Андрій', 'богдан', 'Ірина', 'Яна' ]
```

Масив об'єктів сортуємо за властивістю:

```js
const byPrice = [...products]; // копія (детальніше про ... — в уроці 08)
byPrice.sort((a, b) => a.price - b.price);
console.log(byPrice.map((p) => p.price)); // [ 450, 1200, 1800, 2500 ]
```

> ⚠️ `sort` **змінює (мутує) оригінальний масив**! На відміну від `map` і `filter`. У React мутація даних — часта причина багів.

### 10. `toSorted` — сортування без мутації (ES2023)

`toSorted` робить те саме, що `sort`, але повертає **новий** масив, а оригінал не чіпає:

```js
const temps = [18, 25, 12, 30];
const sortedTemps = temps.toSorted((a, b) => a - b);

console.log(sortedTemps); // [ 12, 18, 25, 30 ]
console.log(temps);       // [ 18, 25, 12, 30 ] — без змін
```

> 💡 У тій же «родині» ES2023 є `toReversed()` (копія замість `reverse()`) і `toSpliced()` (копія замість `splice()`). Працюють у Node.js 20+ і всіх сучасних браузерах.

### 11. Chaining — ланцюжки методів

Оскільки `map`, `filter`, `toSorted` повертають масиви, їх можна викликати один за одним — як фільтри в інтернет-магазині: «в наявності» → «від дорожчих до дешевших» → «показати назви».

```js
const result = products
  .filter((p) => p.inStock)              // 1. лише в наявності
  .toSorted((a, b) => b.price - a.price) // 2. від дорожчих
  .map((p) => `${p.title} (${p.price} грн)`); // 3. рядки для показу

console.log(result);
// [ 'Колонка (2500 грн)', 'Клавіатура (1800 грн)', 'Навушники (1200 грн)' ]
```

Ще приклад — **середня ціна аксесуарів**:

```js
const accessories = products.filter((p) => p.category === 'accessories');
const avg = accessories.reduce((acc, p) => acc + p.price, 0) / accessories.length;
console.log(avg); // 1125
```

> 💡 Пишіть кожен метод ланцюжка з нового рядка — так код читається як рецепт.

### 12. Шпаргалка

| Метод | Що повертає | Мутує? | Коли використовувати |
|---|---|---|---|
| `forEach` | `undefined` | ні | просто виконати дію для кожного |
| `map` | новий масив тієї ж довжини | ні | перетворити кожен елемент |
| `filter` | новий масив (≤ довжини) | ні | відібрати елементи |
| `find` / `findIndex` | елемент / індекс | ні | знайти один елемент |
| `some` / `every` | `true` / `false` | ні | перевірити умову |
| `reduce` | будь-яке значення | ні | сума, середнє, групування |
| `sort` | той самий масив | **так** | сортувати «на місці» |
| `toSorted` | новий масив | ні | сортувати без мутації |

## 🛠 Практика в класі

### Завдання 1. Todo-список

Дано масив задач. Отримайте:
1. масив текстів **невиконаних** задач;
2. кількість виконаних задач;
3. `true`/`false`: чи всі задачі виконані;
4. задачу з `id === 2`.

```js
const todos = [
  { id: 1, text: 'Купити молоко', done: true },
  { id: 2, text: 'Зробити ДЗ з JS', done: false },
  { id: 3, text: 'Подзвонити мамі', done: false },
  { id: 4, text: 'Прибрати кімнату', done: true },
];

// ваш код тут
```

Очікуваний результат:

```
[ 'Зробити ДЗ з JS', 'Подзвонити мамі' ]
2
false
{ id: 2, text: 'Зробити ДЗ з JS', done: false }
```

<details><summary>Рішення</summary>

```js
const pending = todos.filter((t) => !t.done).map((t) => t.text);
console.log(pending);

const doneCount = todos.filter((t) => t.done).length;
console.log(doneCount);

const allDone = todos.every((t) => t.done);
console.log(allDone);

const todo = todos.find((t) => t.id === 2);
console.log(todo);
```

</details>

### Завдання 2. Кошик магазину

1. Порахуйте загальну суму кошика.
2. Створіть новий кошик, де товари дорожчі за 1000 грн мають знижку 10% (поле `price` зменшене).
3. Порахуйте суму нового кошика.
4. Виведіть назву найдорожчої позиції (з урахуванням кількості).

```js
const cart = [
  { title: 'Смартфон', price: 12000, qty: 1 },
  { title: 'Захисне скло', price: 250, qty: 2 },
  { title: 'Павербанк', price: 1500, qty: 1 },
];
```

Очікуваний результат:

```
14000
[ 10800, 250, 1350 ]
12650
Смартфон
```

<details><summary>Рішення</summary>

```js
const total = cart.reduce((acc, item) => acc + item.price * item.qty, 0);
console.log(total); // 14000

const discounted = cart.map((item) => ({
  title: item.title,
  qty: item.qty,
  price: item.price > 1000 ? item.price * 0.9 : item.price,
}));
console.log(discounted.map((item) => item.price)); // [ 10800, 250, 1350 ]

const newTotal = discounted.reduce((acc, item) => acc + item.price * item.qty, 0);
console.log(newTotal); // 12650

const top = cart.reduce((max, item) =>
  item.price * item.qty > max.price * max.qty ? item : max
);
console.log(top.title); // Смартфон
```

</details>

### Завдання 3. Рейтинг студентів

1. Обчисліть середній бал групи (округліть до 1 знака після коми через `toFixed(1)`).
2. Отримайте імена трьох найкращих студентів (від найвищого балу), не змінюючи оригінальний масив.
3. Перевірте, чи є хоч один студент з балом нижче 60.

```js
const students = [
  { name: 'Олена', score: 92 },
  { name: 'Максим', score: 58 },
  { name: 'Ірина', score: 77 },
  { name: 'Тарас', score: 85 },
  { name: 'Софія', score: 99 },
];
```

Очікуваний результат:

```
82.2
[ 'Софія', 'Олена', 'Тарас' ]
true
```

<details><summary>Рішення</summary>

```js
const avg = students.reduce((acc, s) => acc + s.score, 0) / students.length;
console.log(avg.toFixed(1)); // 82.2

const top3 = students
  .toSorted((a, b) => b.score - a.score)
  .slice(0, 3)
  .map((s) => s.name);
console.log(top3);

console.log(students.some((s) => s.score < 60)); // true
```

</details>

## ❌ Типові помилки початківців

| Помилка | Чому так стається | Як правильно |
|---|---|---|
| `arr.map((n) => { n * 2 })` повертає `[undefined, ...]` | У фігурних дужках arrow function потрібен явний `return` | `arr.map((n) => n * 2)` або `arr.map((n) => { return n * 2; })` |
| `arr.map((p) => { title: p.title })` | `{}` сприймаються як тіло функції, а не об'єкт | `arr.map((p) => ({ title: p.title }))` |
| Використовують `map`, але не використовують результат | `map` створює новий масив — без нього це марна робота | Для простих дій — `forEach`; для перетворення — зберігайте результат `map` |
| `[10, 1, 5].sort()` → `[1, 10, 5]` | Без comparator елементи порівнюються як рядки | `sort((a, b) => a - b)` |
| Оригінальний масив «раптом» змінився після `sort` | `sort` мутує масив | Використовуйте `toSorted` або сортуйте копію |
| У `reduce` забули `return acc` у фігурних дужках | Наступний крок отримує `undefined` | Завжди повертайте накопичувач |
| `reduce` без початкового значення на порожньому масиві | `TypeError: Reduce of empty array with no initial value` | Передайте другий аргумент: `reduce(fn, 0)` |
| `find(...)` повернув `undefined`, а далі `.title` | Елемент не знайшовся | Перевірте: `if (item) { ... }` або `item?.title` |
| `['1', '2', '3'].map(parseInt)` → `[1, NaN, NaN]` | `map` передає ще й `index`, а `parseInt` сприймає його як систему числення | `.map((s) => Number(s))` або `.map(Number)` |

## 🏠 Домашнє завдання (~4 год)

Створіть папку `homework-07` і окремий файл для кожного завдання (`task1.js`, `task2.js`, ...). Кожен файл має запускатися командою `node taskN.js` і виводити результати в консоль. **Не використовуйте цикли `for` / `while`** — лише методи масивів.

> 💡 Збережіть папку — на уроці 10 ви завантажите її на GitHub.

### Завдання 1 (базовий). Погода за тиждень

```js
const week = [
  { day: 'Пн', temp: 18, rain: false },
  { day: 'Вт', temp: 22, rain: true },
  { day: 'Ср', temp: 25, rain: false },
  { day: 'Чт', temp: 17, rain: true },
  { day: 'Пт', temp: 21, rain: false },
  { day: 'Сб', temp: 27, rain: false },
  { day: 'Нд', temp: 19, rain: true },
];
```

Виведіть:
1. масив температур;
2. середню температуру (1 знак після коми);
3. максимальну температуру і день, коли вона була;
4. дні, коли було понад 20° і без дощу;
5. чи був хоча б один день з температурою нижче 15°.

### Завдання 2 (середній). Каталог фільмів

Створіть масив щонайменше з 8 фільмів `{ title, year, genre, rating }`. Напишіть функції:
- `getByGenre(movies, genre)` — фільми жанру;
- `getTopRated(movies, n)` — назви `n` найкращих за рейтингом (оригінал не змінювати);
- `getAverageRating(movies)` — середній рейтинг (для порожнього масиву — `0`);
- `hasMoviesBefore(movies, year)` — чи є фільми, випущені раніше вказаного року.

Покажіть роботу кожної функції щонайменше на двох прикладах.

### Завдання 3 (середній). Свої map і filter

Напишіть функції `myMap(array, callback)` і `myFilter(array, callback)`, які працюють як вбудовані методи (callback отримує `item, index, array`). Тут **можна** використати `for...of` або `forEach` всередині. Порівняйте результати з `array.map` і `array.filter` на трьох прикладах.

### Завдання 4 (⭐ просунутий). Аналітика замовлень

```js
const orders = [
  { id: 101, customer: 'Олена', items: [{ title: 'Книга', price: 350, qty: 2 }], status: 'delivered' },
  { id: 102, customer: 'Тарас', items: [{ title: 'Лампа', price: 900, qty: 1 }, { title: 'Батарейки', price: 80, qty: 4 }], status: 'pending' },
  { id: 103, customer: 'Олена', items: [{ title: 'Навушники', price: 1200, qty: 1 }], status: 'delivered' },
  { id: 104, customer: 'Ірина', items: [{ title: 'Чашка', price: 200, qty: 3 }], status: 'cancelled' },
];
```

1. Додайте кожному замовленню (через `map`, без мутації) поле `total`.
2. Порахуйте загальний дохід лише з доставлених (`delivered`) замовлень.
3. Через `reduce` побудуйте об'єкт «клієнт → сума всіх його не скасованих замовлень».
4. Виведіть клієнтів, відсортованих за сумою від більшої до меншої.

**Критерії оцінювання** (100 балів):

- [ ] Завдання 1: всі 5 пунктів правильні — 20 балів
- [ ] Завдання 2: 4 функції працюють, оригінал не мутується — 25 балів
- [ ] Завдання 3: `myMap` / `myFilter` дають той самий результат, що й вбудовані — 20 балів
- [ ] Завдання 4: всі 4 пункти — 25 балів
- [ ] Якість коду: `const`/`let`, зрозумілі імена змінних, немає циклів там, де заборонено, коментарі українською — 10 балів

## ❓ Питання для самоперевірки

1. Що таке callback-функція? Наведіть приклад.
2. Чим `map` відрізняється від `forEach`?
3. Чим `find` відрізняється від `filter`? Що повертає кожен, якщо нічого не знайдено?
4. Що поверне `[].every((x) => x > 0)` і чому?
5. Для чого другий аргумент у `reduce`? Що буде, якщо його не передати для порожнього масиву?
6. Чому `[10, 9, 100].sort()` дає `[10, 100, 9]`? Як виправити?
7. Яка різниця між `sort` і `toSorted`? Чому це важливо?
8. Як повернути об'єкт з arrow function в один рядок?
9. Перепишіть цикл, що рахує суму парних чисел масиву, через ланцюжок методів.

<details><summary>Відповіді (для викладача)</summary>

1. Функція, яку передають як аргумент іншій функції, щоб та викликала її пізніше/для кожного елемента. Напр. `[1, 2].forEach((n) => console.log(n))`.
2. `map` повертає новий масив з результатами callback; `forEach` повертає `undefined` і використовується лише для побічних дій (вивід, запис).
3. `find` повертає перший підходящий елемент (або `undefined`) і зупиняється; `filter` повертає масив усіх підходящих (або `[]`).
4. `true` — для порожнього масиву умова «всі елементи підходять» вважається виконаною (немає жодного контрприкладу).
5. Це початкове значення накопичувача `acc`. Без нього на порожньому масиві — `TypeError`; на непорожньому `acc` стартує з першого елемента.
6. Без comparator елементи порівнюються як рядки: `'10' < '100' < '9'`. Виправлення: `.sort((a, b) => a - b)`.
7. `sort` змінює оригінальний масив і повертає його ж; `toSorted` повертає нову відсортовану копію. Важливо, бо мутації спільних даних спричиняють баги (особливо в React-стані).
8. Взяти об'єкт у круглі дужки: `(p) => ({ name: p.title })`.
9. `nums.filter((n) => n % 2 === 0).reduce((acc, n) => acc + n, 0)`.

</details>

## 📚 Корисні ресурси

- [javascript.info — Методи масивів (укр.)](https://uk.javascript.info/array-methods)
- [MDN — Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)
- [MDN — Array.prototype.reduce()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce)
- [MDN — Array.prototype.sort()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort)
- [MDN — Array.prototype.toSorted()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/toSorted)
- [MDN — String.prototype.localeCompare()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/localeCompare)

**Наступний урок:** [08-objects.md](08-objects.md) — Об'єкти, деструктуризація, spread/rest, JSON
