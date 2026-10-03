# Урок 13. Scope, hoisting, closures

> **Модуль 1. Фундамент JavaScript та Git** · Аудиторно: 2 год · Самостійно: 4 год

## 🎯 Мета уроку

Зрозуміти, де «живуть» змінні в JavaScript, чому деякі з них доступні раніше, ніж оголошені, і як функції «запам'ятовують» своє оточення (closures). Це одна з найпопулярніших тем на технічних співбесідах і основа для React hooks у Модулі 2.

**Після уроку студент зможе:**

- визначити, у якій області видимості (scope) доступна змінна: global, function чи block;
- пояснити лексичний scope і ланцюжок областей видимості (scope chain);
- передбачити поведінку коду з hoisting та пояснити Temporal Dead Zone (TDZ);
- створити closure і використати його для лічильника, приватних даних та фабрики функцій;
- знайти й виправити класичний баг із `var` у циклі з `setTimeout`.

## 📋 Передумови

- Урок 02: `let`, `const`, `var` (на рівні «використовуємо `const`/`let`, `var` — застарілий»).
- Урок 04: цикл `for`.
- Урок 06: Function Declaration, Function Expression, arrow functions, параметри, `return`.
- Урок 07: функції як аргументи (callback у `map`, `forEach`).

## ⏱ План заняття (для викладача)

| Час | Етап | Що робимо |
|---|---|---|
| 0:00–0:10 | Розминка | Задача-загадка: «що виведе код?» (змінна з однаковим ім'ям усередині й зовні функції) |
| 0:10–0:30 | Теорія | Scope: global, function, block; lexical scope, scope chain, shadowing |
| 0:30–0:50 | Теорія | Hoisting: function declaration, `var`, `let/const`, TDZ |
| 0:50–1:15 | Теорія | Closures: що це, лічильник, приватні дані, фабрики функцій |
| 1:15–1:25 | Теорія | Класичний баг `var` + цикл + `setTimeout` |
| 1:25–1:55 | Практика | Завдання 1–3 |
| 1:55–2:00 | Підсумок | Питання, пояснення домашнього завдання |

## 📖 Теорія

### Що таке scope

**Scope (область видимості)** — частина коду, у якій змінна «видима» і нею можна користуватися.

**Аналогія:** будинок із кімнатами. Те, що лежить у коридорі (глобальний scope), бачать усі мешканці з будь-якої кімнати. Те, що лежить у вашій кімнаті (scope функції), бачите лише ви. А те, що в шухляді столу (блок `{}`), видно лише коли шухляда відкрита.

У JavaScript є три основні види scope:

| Scope | Де створюється | Хто його створює |
|---|---|---|
| Global | Поза будь-якими функціями та блоками | `var`, `let`, `const`, function |
| Function | Усередині функції | `var`, `let`, `const`, параметри |
| Block | Усередині `{ }` (if, for, while, просто `{}`) | тільки `let` і `const` |

### Global scope

```js
const appName = 'Weather App'; // глобальна змінна

function showTitle() {
  console.log(appName); // бачимо глобальну змінну
}

showTitle(); // Weather App
console.log(appName); // Weather App
```

> ⚠️ Глобальні змінні доступні звідусіль — і змінити їх теж можна звідусіль. У великих програмах це джерело багів. Правило: **мінімум глобальних змінних**.

### Function scope

Змінні, оголошені всередині функції, не видно ззовні.

```js
function calculateDiscount(price) {
  const discount = 0.1; // локальна змінна
  return price - price * discount;
}

console.log(calculateDiscount(1000)); // 900
console.log(discount); // ReferenceError: discount is not defined
```

Параметри функції (`price`) теж локальні.

### Block scope

`let` і `const` живуть лише всередині фігурних дужок, де їх оголошено. `var` блоків **не помічає** — тільки функції.

```js
const temperature = 25;

if (temperature > 20) {
  const message = 'Тепло';
  var oldStyle = 'Я витік з блоку';
  console.log(message); // Тепло
}

console.log(oldStyle); // Я витік з блоку  ← var ігнорує блок!
console.log(message);  // ReferenceError: message is not defined
```

```js
for (let i = 0; i < 3; i++) {
  // i існує тільки тут
}
console.log(typeof i); // undefined (змінної i немає)

for (var j = 0; j < 3; j++) {}
console.log(j); // 3 ← var «витік» з циклу
```

> 💡 Саме через цю непередбачуваність у сучасному коді `var` не використовують. Пишемо `const` за замовчуванням, `let` — коли значення змінюється.

### Lexical scope і scope chain

**Lexical (лексичний) scope** означає: функція бачить змінні того місця, де вона **написана** в коді, а не того, де її **викликали**.

Якщо змінну не знайдено в поточному scope, JavaScript шукає її на рівень вище, потім ще вище — аж до глобального. Цей ланцюжок називається **scope chain**.

```js
const city = 'Київ'; // global

function outer() {
  const country = 'Україна'; // scope outer

  function inner() {
    const street = 'Хрещатик'; // scope inner
    console.log(`${street}, ${city}, ${country}`);
    // street → знайдено в inner
    // country → не в inner → шукаємо в outer → знайдено
    // city → не в inner, не в outer → global → знайдено
  }

  inner();
}

outer(); // Хрещатик, Київ, Україна
```

Пошук іде **лише назовні** (від внутрішнього до зовнішнього), ніколи навпаки: `outer` не бачить `street`.

Приклад, що доводить «лексичність»:

```js
const user = 'Гість';

function greet() {
  console.log(`Привіт, ${user}`);
}

function login() {
  const user = 'Олена';
  greet(); // викликаємо тут, але greet написана на глобальному рівні
}

login(); // Привіт, Гість  ← не «Олена»!
```

### Shadowing (затінення)

Якщо у внутрішньому scope оголошено змінну з таким самим ім'ям, вона «затінює» зовнішню.

```js
const price = 100;

function applySale() {
  const price = 80; // нова змінна, зовнішню не змінює
  console.log(price); // 80
}

applySale();
console.log(price); // 100
```

> 💡 Затінення — не помилка, але воно заплутує. Краще давати різні імена: `basePrice`, `salePrice`.

### Hoisting (підняття)

**Hoisting** — поведінка, коли JavaScript перед виконанням коду «проглядає» його і реєструє всі оголошення в їхньому scope. Через це деякі речі можна використовувати **до** рядка, де вони написані.

**Аналогія:** перед уроком викладач читає журнал і знає імена всіх студентів, хоча ще ніхто не встиг сказати «присутній».

Але поводяться різні оголошення по-різному:

| Оголошення | Піднімається? | Значення до рядка оголошення |
|---|---|---|
| `function declaration` | Так, повністю | Готова функція — можна викликати |
| `var` | Так | `undefined` |
| `let`, `const` | Так, але без ініціалізації | Доступ → `ReferenceError` (TDZ) |
| Function Expression / arrow (`const fn = ...`) | Як `const` | `ReferenceError` (TDZ) |

**Function declaration** — можна викликати до оголошення:

```js
console.log(sum(2, 3)); // 5

function sum(a, b) {
  return a + b;
}
```

**var** — змінна існує, але порожня:

```js
console.log(score); // undefined (не помилка!)
var score = 10;
console.log(score); // 10

// JavaScript «бачить» це приблизно так:
// var score;            ← оголошення піднялося
// console.log(score);   ← undefined
// score = 10;           ← присвоєння лишилося на місці
```

**let / const** — помилка:

```js
console.log(total); // ReferenceError: Cannot access 'total' before initialization
const total = 500;
```

**Arrow function / Function Expression:**

```js
console.log(multiply(2, 3)); // ReferenceError: Cannot access 'multiply' before initialization

const multiply = (a, b) => a * b;
```

### Temporal Dead Zone (TDZ)

**TDZ («тимчасова мертва зона»)** — проміжок від початку scope до рядка, де `let`/`const` оголошено. У цій зоні змінна вже існує (JS про неї знає), але звертатися до неї заборонено.

```js
function showStatus() {
  // ── TDZ для status починається ──
  // console.log(status); // ReferenceError
  // ── TDZ закінчується на наступному рядку ──
  const status = 'online';
  console.log(status); // online
}

showStatus();
```

Доказ того, що змінна «піднялася», навіть у TDZ:

```js
const theme = 'light';

function render() {
  console.log(theme); // ReferenceError, а не 'light'!
  const theme = 'dark';
}

render();
```

Якби `theme` всередині `render` не піднімалася, JS узяв би глобальну `'light'`. Але локальна `theme` уже зареєстрована в scope функції — і вона в TDZ.

> 💡 TDZ — це **добре**: вона ловить помилки «використання до оголошення», які `var` мовчки перетворював на `undefined`.

### Closures (замикання)

**Closure** — це функція разом із «рюкзаком» змінних із зовнішнього scope, де її створено. Функція пам'ятає ці змінні **навіть після того, як зовнішня функція завершилася**.

**Аналогія:** ви переїхали з батьківського дому, але взяли з собою ключ. Будинку вже «немає поруч», а доступ до нього у вас залишився.

```js
function createGreeting(name) {
  // name живе в scope createGreeting
  return function () {
    console.log(`Привіт, ${name}!`);
  };
}

const greetAnna = createGreeting('Анна');
// createGreeting вже завершилася, але...
greetAnna(); // Привіт, Анна!  ← функція пам'ятає name
```

Чому це працює: внутрішня функція має посилання на свій лексичний scope. Поки на функцію є посилання (`greetAnna`), її «рюкзак» не видаляється з пам'яті.

> 💡 Насправді **кожна** функція в JS — це closure: вона завжди пам'ятає, де її створено. Але слово «closure» зазвичай вживають, коли функція використовує зовнішні змінні після завершення зовнішньої функції.

### Практичне використання 1: лічильник

```js
function createCounter() {
  let count = 0; // «приватна» змінна

  return () => {
    count += 1;
    return count;
  };
}

const likeCounter = createCounter();
console.log(likeCounter()); // 1
console.log(likeCounter()); // 2
console.log(likeCounter()); // 3

const viewCounter = createCounter(); // новий виклик — новий «рюкзак»
console.log(viewCounter()); // 1
console.log(likeCounter()); // 4  ← лічильники незалежні
```

Кожен виклик `createCounter()` створює **новий** scope з власним `count`.

### Практичне використання 2: приватні дані

Ззовні неможливо змінити `count` напряму — лише через функції, які ми дозволили. Так ми захищаємо дані від випадкових змін.

```js
function createWallet(initialBalance) {
  let balance = initialBalance; // доступна тільки методам нижче

  return {
    deposit(amount) {
      if (amount <= 0) {
        console.log('Сума має бути більшою за 0');
        return;
      }
      balance += amount;
    },
    withdraw(amount) {
      if (amount > balance) {
        console.log('Недостатньо коштів');
        return;
      }
      balance -= amount;
    },
    getBalance() {
      return balance;
    },
  };
}

const wallet = createWallet(500);
wallet.deposit(200);
wallet.withdraw(1000); // Недостатньо коштів
console.log(wallet.getBalance()); // 700
console.log(wallet.balance); // undefined — напряму не дістати
wallet.balance = 1_000_000; // створили нову властивість, але...
console.log(wallet.getBalance()); // 700 — справжній баланс не змінився
```

### Практичне використання 3: фабрики функцій

**Фабрика функцій** — функція, яка створює інші, налаштовані функції.

```js
const createMultiplier = (factor) => (number) => number * factor;

const double = createMultiplier(2);
const triple = createMultiplier(3);

console.log(double(5)); // 10
console.log(triple(5)); // 15
```

Приклад з реального застосунку — форматування цін у різних валютах:

```js
const createPriceFormatter = (currency) => (amount) =>
  `${amount.toFixed(2)} ${currency}`;

const formatUAH = createPriceFormatter('грн');
const formatUSD = createPriceFormatter('$');

console.log(formatUAH(1250)); // 1250.00 грн
console.log(formatUSD(30.5)); // 30.50 $

const prices = [100, 249.9, 15];
console.log(prices.map(formatUAH)); // [ '100.00 грн', '249.90 грн', '15.00 грн' ]
```

Ще один приклад — валідатор мінімальної довжини для форм:

```js
const minLength = (min) => (value) => value.trim().length >= min;

const isValidName = minLength(2);
const isValidPassword = minLength(8);

console.log(isValidName('Я')); // false
console.log(isValidPassword('superSecret')); // true
```

> 💡 У Модулі 2 ви побачите closures скрізь: обробники подій у React-компонентах «замикають» state та props.

### Класичний баг: `var` у циклі з `setTimeout`

`setTimeout(fn, ms)` виконує функцію `fn` через `ms` мілісекунд (детально про це — в уроці 15). Важливо: **цикл встигає повністю завершитися раніше**, ніж спрацює перший таймер.

```js
for (var i = 1; i <= 3; i++) {
  setTimeout(() => {
    console.log(i);
  }, 1000);
}
// Через секунду:
// 4
// 4
// 4
```

Чому не `1, 2, 3`?

1. `var i` — **одна** змінна на всю функцію (або глобальна), бо `var` не має block scope.
2. Усі три стрілкові функції замикають **ту саму** `i`.
3. Поки таймери чекають, цикл доходить до `i = 4` і завершується.
4. Через секунду всі три функції читають ту саму `i`, яка вже дорівнює 4.

**Рішення 1 (сучасне): `let`.** Для `let` у циклі `for` на **кожній ітерації створюється нова змінна** `i`, тож кожна функція замикає свою.

```js
for (let i = 1; i <= 3; i++) {
  setTimeout(() => {
    console.log(i);
  }, 1000);
}
// 1
// 2
// 3
```

**Рішення 2 (історичне, до ES6): closure через додаткову функцію.** Варто знати, бо часто трапляється в старому коді і на співбесідах.

```js
for (var i = 1; i <= 3; i++) {
  ((index) => {
    setTimeout(() => {
      console.log(index);
    }, 1000);
  })(i); // IIFE — функція, що одразу викликається; кожен виклик має власний index
}
// 1
// 2
// 3
```

> ⚠️ Цей самий баг трапляється при навішуванні обробників кліків у циклі. З `let` / `const` і `forEach` його не буде.

### Коротко: пам'ятка

```js
// ✅ Сучасний стиль, що уникає проблем зі scope і hoisting
const API_URL = 'https://example.com'; // const за замовчуванням
let attempts = 0;                       // let — якщо значення змінюється
// var — не використовуємо

// Оголошуємо змінні та стрілкові функції ДО використання
const formatTemp = (t) => `${Math.round(t)}°C`;
console.log(formatTemp(21.6)); // 22°C
```

## 🛠 Практика в класі

### Завдання 1. «Що виведе код?»

Не запускаючи, запишіть у зошит, що виведе кожен фрагмент. Потім перевірте в консолі браузера або через `node`.

```js
// А
let x = 1;
function a() {
  let x = 2;
  console.log(x);
}
a();
console.log(x);

// Б
console.log(typeof hello);
console.log(typeof bye);
function hello() {}
var bye = () => {};

// В
const level = 'global';
function first() {
  console.log(level);
}
function second() {
  const level = 'second';
  first();
}
second();

// Г
let count = 0;
{
  let count = 10;
  count++;
}
console.log(count);
```

**Очікуваний результат:** правильно передбачити всі 4 фрагменти та пояснити чому.

<details><summary>Рішення</summary>

```
А: 2, потім 1         — shadowing, зовнішня x не змінюється
Б: 'function', 'undefined' — function declaration піднімається повністю,
                             var bye піднімається як undefined
В: 'global'           — lexical scope: first бачить змінні там, де написана
Г: 0                  — count всередині блоку — окрема змінна
```

</details>

### Завдання 2. Лічильник товарів у кошику

Напишіть функцію `createCart()`, що повертає об'єкт з методами:

- `add(title)` — додає товар (рядок) у приватний масив;
- `remove(title)` — видаляє перший товар з такою назвою;
- `getCount()` — повертає кількість товарів;
- `getItems()` — повертає **копію** масиву (щоб ззовні не можна було змінити оригінал).

Масив товарів має бути недоступний ззовні.

```js
const cart = createCart();
cart.add('Футболка');
cart.add('Кепка');
cart.add('Футболка');
cart.remove('Футболка');
console.log(cart.getCount()); // 2
console.log(cart.getItems()); // [ 'Кепка', 'Футболка' ]

const items = cart.getItems();
items.push('Хак');
console.log(cart.getCount()); // 2 — оригінал не змінився
console.log(cart.items); // undefined
```

<details><summary>Рішення</summary>

```js
function createCart() {
  const items = []; // приватний масив — живе в closure

  return {
    add(title) {
      items.push(title);
    },
    remove(title) {
      const index = items.indexOf(title);
      if (index !== -1) {
        items.splice(index, 1);
      }
    },
    getCount() {
      return items.length;
    },
    getItems() {
      return [...items]; // копія через spread
    },
  };
}
```

</details>

### Завдання 3. Фабрика знижок і виправлення бага

**Частина А.** Напишіть фабрику `createDiscount(percent)`, яка повертає функцію, що приймає ціну і повертає ціну зі знижкою (округлену до цілих).

```js
const blackFriday = createDiscount(30);
const studentDiscount = createDiscount(10);
console.log(blackFriday(1000)); // 700
console.log(studentDiscount(1999)); // 1799
console.log([500, 1200].map(blackFriday)); // [ 350, 840 ]
```

**Частина Б.** Код має вивести «Крок 1», «Крок 2», «Крок 3» з інтервалом пів секунди, але виводить «Крок 4» тричі. Виправте двома способами.

```js
for (var step = 1; step <= 3; step++) {
  setTimeout(() => console.log(`Крок ${step}`), step * 500);
}
```

<details><summary>Рішення</summary>

```js
// Частина А
const createDiscount = (percent) => (price) =>
  Math.round(price * (1 - percent / 100));
```

```js
// Частина Б, спосіб 1: let створює нову змінну на кожній ітерації
for (let step = 1; step <= 3; step++) {
  setTimeout(() => console.log(`Крок ${step}`), step * 500);
}

// Частина Б, спосіб 2: IIFE замикає копію значення
for (var step = 1; step <= 3; step++) {
  ((current) => {
    setTimeout(() => console.log(`Крок ${current}`), current * 500);
  })(step);
}
```

Зверніть увагу: затримка `step * 500` обчислюється одразу під час ітерації (1×500, 2×500, 3×500), тому інтервали правильні навіть з `var`. Помилка лише у значенні, яке читається пізніше всередині callback.

</details>

## ❌ Типові помилки початківців

| Помилка | Чому | Як правильно |
|---|---|---|
| Використання `var` | Немає block scope, hoisting дає `undefined` замість помилки | `const` за замовчуванням, `let` для змін |
| Виклик arrow function до її оголошення | `const fn = () => {}` у TDZ до рядка оголошення | Оголошувати функції вище за виклик або використати function declaration |
| Думати, що функція бачить змінні місця **виклику** | Scope лексичний — важливо, де функцію **написано** | Передавати потрібні дані через параметри |
| Змінювати глобальні змінні з багатьох функцій | Важко відстежити, хто і коли змінив | Тримати стан у closure або передавати параметрами |
| Очікувати, що кожен виклик фабрики ділить один стан | Кожен виклик створює новий scope | Якщо потрібен спільний стан — один екземпляр (`const counter = createCounter()`) |
| Повертати з closure сам приватний масив/об'єкт | Ззовні можна його мутувати — «приватність» зламана | Повертати копію (`[...items]`, `{ ...obj }`) |
| `var` у циклі з `setTimeout`/обробниками | Усі callback ділять одну змінну | `let` у циклі або `forEach` |
| Однакові імена змінних на різних рівнях (shadowing) | Легко сплутати, яку змінну змінюєте | Різні, описові імена |

## 🏠 Домашнє завдання (~4 год)

Створіть репозиторій `js-scope-closures` (публічний). Кожне завдання — в окремій гілці та окремому PR з описом за шаблоном з уроку 12. Розв'язки — у файлах `task1.js`, `task2.js`, … з прикладами виклику та очікуваним виводом у коментарях. Здати посилання на репозиторій з усіма змердженими PR.

### Завдання 1 (базовий). Пояснення hoisting і scope — ~45 хв

Для кожного фрагмента у файлі `task1.js` напишіть у коментарі, що виведе код і **чому** (1–2 речення), використовуючи терміни: scope chain, hoisting, TDZ, shadowing.

> 💡 Деякі фрагменти завершуються помилкою — перевіряйте кожен окремо (наприклад, по одному в консолі браузера).

```js
// 1
console.log(a);
var a = 5;

// 2
function test() {
  console.log(b);
  let b = 3;
}
test();

// 3
const name = 'Ігор';
function sayName() {
  const name = 'Марія';
  return () => name;
}
console.log(sayName()());

// 4
if (true) {
  var inside = 'var';
  let insideLet = 'let';
}
console.log(inside);
console.log(typeof insideLet);

// 5
console.log(getTotal(2, 3));
function getTotal(a, b) {
  return a + b;
}
console.log(getDiscount(100));
const getDiscount = (p) => p * 0.9;
```

### Завдання 2 (базовий). Лічильник з налаштуваннями — ~45 хв

Створіть `createCounter({ start = 0, step = 1, max = Infinity } = {})`, що повертає об'єкт з методами `increment()`, `decrement()`, `reset()`, `getValue()`. Значення не може перевищувати `max` і бути меншим за `start`. Покажіть два незалежні лічильники.

```js
const likes = createCounter({ start: 0, step: 1, max: 3 });
likes.increment(); likes.increment(); likes.increment(); likes.increment();
console.log(likes.getValue()); // 3
likes.reset();
console.log(likes.getValue()); // 0
```

### Завдання 3 (середній). Історія пошуку — ~1 год

Створіть `createSearchHistory(limit)` для погодного застосунку:

- `add(city)` — додає місто на початок; якщо місто вже є (без урахування регістру й пробілів) — переносить його на початок, а не дублює;
- зберігає не більше `limit` останніх записів;
- `getAll()` — повертає копію масиву;
- `clear()` — очищає історію.

```js
const history = createSearchHistory(3);
history.add('Київ');
history.add('Львів');
history.add(' київ ');
history.add('Одеса');
history.add('Дніпро');
console.log(history.getAll()); // [ 'Дніпро', 'Одеса', 'київ' ]
```

### Завдання 4 (середній). Функція `once` і лічильник викликів — ~45 хв

1. `once(fn)` — повертає функцію, яка викликає `fn` лише перший раз, а надалі повертає перший результат.
2. `withCallCount(fn)` — повертає функцію-обгортку, що викликає `fn` і має метод `getCalls()`, який повертає кількість викликів (підказка: функція — це об'єкт, їй можна додати властивість).

```js
const initApp = once(() => {
  console.log('Застосунок ініціалізовано');
  return 42;
});
console.log(initApp()); // Застосунок ініціалізовано  42
console.log(initApp()); // 42

const trackedSum = withCallCount((a, b) => a + b);
trackedSum(1, 2);
trackedSum(3, 4);
console.log(trackedSum.getCalls()); // 2
```

### Завдання 5 (⭐ просунутий). `memoize` — ~45 хв

Напишіть `memoize(fn)` — повертає функцію, яка кешує результати для одного аргументу-примітиву (використайте `Map` або об'єкт у closure). Перевірте на «повільній» функції:

```js
const slowSquare = (n) => {
  for (let i = 0; i < 1e8; i++) {} // імітація важких обчислень
  return n * n;
};
const fastSquare = memoize(slowSquare);

console.time('перший');
console.log(fastSquare(9)); // 81
console.timeEnd('перший'); // перший: ~100ms

console.time('другий');
console.log(fastSquare(9)); // 81
console.timeEnd('другий'); // другий: ~0.05ms
```

У README поясніть, як closure робить кешування можливим.

### Критерії оцінювання

| Критерій | Бали |
|---|:---:|
| Завдання 1: всі 5 фрагментів правильно пояснено з термінами | 15 |
| Завдання 2: лічильник працює, межі враховано, приватний стан | 15 |
| Завдання 3: історія без дублів, ліміт, копія масиву | 20 |
| Завдання 4: `once` і `withCallCount` працюють правильно | 20 |
| ⭐ Завдання 5: `memoize` з кешем у closure, пояснення в README | 10 |
| Тільки `const`/`let`, зрозумілі імена, коментарі українською | 10 |
| Кожне завдання — окрема гілка і PR з описом, PR змерджені | 10 |
| **Разом** | **100** |

## ❓ Питання для самоперевірки

1. Які види scope є в JavaScript? Яким оголошенням відповідає block scope?
2. Що таке lexical scope? Наведіть приклад, де він важливий.
3. Як працює scope chain?
4. Що буде, якщо звернутися до `var`-змінної до її оголошення? А до `let`?
5. Що таке Temporal Dead Zone?
6. Чому function declaration можна викликати до оголошення, а arrow function — ні?
7. Дайте визначення closure своїми словами.
8. Як за допомогою closure зробити «приватні» дані?
9. Чому `for (var i ...)` з `setTimeout` виводить однакові значення і як це виправити?
10. Що виведе `createCounter()()` двічі поспіль, якщо `createCounter` повертає лічильник з прикладу уроку? Чому?

<details><summary>Відповіді (для викладача)</summary>

1. Global, function, block. Block scope мають лише `let` і `const` (а також `class`); `var` його ігнорує.
2. Функція бачить змінні з місця, де її оголошено в коді, а не з місця виклику. Приклад `greet()`/`login()` з уроку: виводить «Гість», а не «Олена».
3. Якщо змінна не знайдена в поточному scope, JS шукає в зовнішньому, потім ще вище, аж до global. Якщо не знайдено ніде — `ReferenceError`.
4. `var` → `undefined` (оголошення піднялося, присвоєння — ні). `let`/`const` → `ReferenceError: Cannot access ... before initialization`.
5. Ділянка від початку scope до рядка оголошення `let`/`const`, коли змінна вже зареєстрована, але доступ до неї заборонено.
6. Function declaration піднімається повністю разом з тілом. Arrow function присвоюється змінній `const`, тож до рядка присвоєння вона в TDZ.
7. Функція, яка пам'ятає змінні зовнішнього scope, де її створено, і має до них доступ навіть після завершення зовнішньої функції.
8. Оголосити змінну всередині функції-фабрики і повернути лише методи, які з нею працюють. Ззовні змінна недоступна.
9. `var` створює одну змінну на весь цикл; callback-и виконуються після завершення циклу і читають кінцеве значення. Виправлення: `let` (нова змінна на кожній ітерації) або IIFE з параметром.
10. `1` і `1` — кожен вираз `createCounter()` створює новий scope з новим `count = 0`.

</details>

## 📚 Корисні ресурси

- [javascript.info (uk): Область видимості змінної, замикання](https://uk.javascript.info/closure)
- [javascript.info (uk): Застаріле ключове слово "var"](https://uk.javascript.info/var)
- [javascript.info (uk): Глобальний об'єкт](https://uk.javascript.info/global-object)
- [MDN: Closures](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Closures)
- [MDN: Scope (Glossary)](https://developer.mozilla.org/en-US/docs/Glossary/Scope)
- [MDN: Hoisting (Glossary)](https://developer.mozilla.org/en-US/docs/Glossary/Hoisting)
- [MDN: let — Temporal dead zone](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/let#temporal_dead_zone_tdz)

**Наступний урок:** [14-context-this.md](14-context-this.md) — Context: this, call/apply/bind
