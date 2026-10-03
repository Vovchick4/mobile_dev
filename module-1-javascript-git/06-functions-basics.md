# Урок 06. Функції: основи

> **Модуль 1. Фундамент JavaScript та Git** · Аудиторно: 2 год · Самостійно: 4 год

## 🎯 Мета уроку

Навчитися виносити повторюваний код у функції, передавати в них дані та отримувати результат, а також познайомитися з ідеєю callback-функцій і чистих функцій — фундаментом для методів масивів, асинхронності та React.

**Після уроку студент зможе:**

- оголошувати функції трьома способами: declaration, expression і arrow function;
- використовувати параметри, значення за замовчуванням (default parameters) і `return`;
- пояснити різницю між `return` і `console.log`;
- передавати функцію як аргумент (callback) і викликати її всередині іншої функції;
- відрізняти чисті функції (pure functions) від функцій з побічними ефектами;
- давати функціям зрозумілі імена і розбивати задачу на маленькі функції.

## 📋 Передумови

- Уроки 02–05: змінні, типи, умови, цикли, масиви.

## ⏱ План заняття (для викладача)

| Час | Етап | Що робимо |
|---|---|---|
| 0–10 хв | Розминка | Розбір ДЗ по масивах; показуємо дубльований код з ДЗ — «як цього уникнути?» |
| 10–25 хв | Що таке функція | Аналогія з рецептом, оголошення і виклик, function declaration |
| 25–45 хв | Параметри і `return` | Параметри vs аргументи, default parameters, `return` vs `console.log`, ранній вихід |
| 45–55 хв | Expression і arrow | Function expression, стрілкові функції, неявний `return` |
| 55–60 хв | Перерва | |
| 60–70 хв | Локальні змінні | Змінні всередині функції не видно ззовні (поглиблено — урок 13) |
| 70–85 хв | Callbacks | Функція як значення, передача функції в функцію |
| 85–95 хв | Чисті функції та іменування | Pure vs impure, правила назв, одна функція — одна задача |
| 95–115 хв | Практика | Завдання 1–3 |
| 115–120 хв | Підсумок | Питання, пояснення ДЗ |
| | **Разом** | **120 хв (2 год)** |

## 📖 Теорія

### 1. Що таке функція і навіщо вона

**Функція** — це іменований блок коду, який можна викликати багато разів. Аналогія — **рецепт** або **кавомашина**:

- кладете **інгредієнти** (параметри) — зерна, воду, молоко;
- натискаєте кнопку (**виклик**);
- отримуєте **результат** (`return`) — капучино.

Вам не треба щоразу знати, як усе влаштовано всередині, — достатньо знати, що покласти і що отримаєте.

Без функцій код дублюється:

```js
// ❌ Те саме тричі
const price1 = 1200;
console.log(`${(price1 * 0.9).toFixed(2)} грн`);
const price2 = 450;
console.log(`${(price2 * 0.9).toFixed(2)} грн`);
const price3 = 89.9;
console.log(`${(price3 * 0.9).toFixed(2)} грн`);
```

Якщо знижка зміниться з 10% на 15% — правити треба в трьох місцях (і десь обов'язково забудете). Принцип **DRY** (Don't Repeat Yourself — «не повторюйся») каже: винеси повторюване в функцію.

### 2. Function declaration — оголошення функції

```js
function sayHello() {
  console.log("Привіт!");
}

sayHello(); // Привіт!
sayHello(); // Привіт!
```

Анатомія:

```
function  greetUser  (name)   {  ...  }
   │          │         │         │
ключове     ім'я    параметри   тіло
 слово
```

> ⚠️ Оголошення функції **не виконує** її. Код у тілі запускається лише під час **виклику** — `ім'я()` з круглими дужками.

> ℹ️ Function declaration можна викликати **до** її оголошення у файлі — це наслідок hoisting («підняття»). Детально — в уроці 13. Але для читабельності краще спочатку оголосити, потім викликати.

### 3. Параметри та аргументи

**Параметри** — «змінні-заготовки» в оголошенні. **Аргументи** — конкретні значення, які передаємо під час виклику.

```js
//                  параметри
function greetUser(name, city) {
  console.log(`Привіт, ${name} з міста ${city}!`);
}

//        аргументи
greetUser("Оля", "Львів");   // Привіт, Оля з міста Львів!
greetUser("Петро", "Дніпро"); // Привіт, Петро з міста Дніпро!
```

Порядок аргументів має значення — вони потрапляють у параметри **за позицією**:

```js
greetUser("Львів", "Оля"); // Привіт, Львів з міста Оля! 🙃
```

Якщо аргумент не передали — параметр дорівнює `undefined`. Зайві аргументи ігноруються:

```js
greetUser("Оля");                    // Привіт, Оля з міста undefined!
greetUser("Оля", "Львів", "зайве");  // Привіт, Оля з міста Львів!
```

### 4. Параметри за замовчуванням (default parameters)

```js
function greetUser(name = "Гість", city = "Київ") {
  console.log(`Привіт, ${name} з міста ${city}!`);
}

greetUser();               // Привіт, Гість з міста Київ!
greetUser("Оля");          // Привіт, Оля з міста Київ!
greetUser("Оля", "Одеса"); // Привіт, Оля з міста Одеса!
greetUser(undefined, "Рівне"); // Привіт, Гість з міста Рівне!
greetUser(null, "Рівне");  // Привіт, null з міста Рівне! ← null НЕ замінюється
```

> 💡 Значення за замовчуванням спрацьовує лише для `undefined` (як і `??` спрацьовує для `null`/`undefined`, але тут — лише `undefined`).

### 5. `return` — повернення результату

`return` повертає значення з функції в місце виклику. Результат можна зберегти у змінну, передати далі, використати у виразі.

```js
function calcDiscountedPrice(price, discountPercent = 10) {
  return price - (price * discountPercent) / 100;
}

const finalPrice = calcDiscountedPrice(1200);
console.log(finalPrice);                       // 1080
console.log(calcDiscountedPrice(500, 20));     // 400
console.log(calcDiscountedPrice(100) + 50);    // 140 — результат у виразі
```

**`return` vs `console.log`** — головна плутанина початківців:

```js
function sumLog(a, b) {
  console.log(a + b); // лише ПОКАЗУЄ на екрані
}

function sumReturn(a, b) {
  return a + b;       // ПОВЕРТАЄ значення в код
}

const x = sumLog(2, 3);    // виведе 5
const y = sumReturn(2, 3); // нічого не виведе

console.log(x); // undefined ← функція без return повертає undefined
console.log(y); // 5
```

Аналогія: `console.log` — кухар **показав** страву через вікно. `return` — кухар **віддав** вам тарілку, і ви можете з нею щось робити.

> 💡 Функції, що **обчислюють**, мають **повертати** результат, а не виводити. Виводити — справа коду, який функцію викликав.

**`return` завершує функцію** — код після нього не виконується:

```js
function checkAge(age) {
  return age >= 18;
  console.log("Цей рядок ніколи не виконається");
}
```

**Ранній вихід (early return / guard clause)** — замість глибоких `if/else` спочатку відсікаємо «погані» випадки:

```js
function getDeliveryCost(orderTotal, isPremium) {
  if (isPremium) return 0;
  if (orderTotal >= 1000) return 0;
  if (orderTotal >= 500) return 50;
  return 90;
}

console.log(getDeliveryCost(750, false)); // 50
console.log(getDeliveryCost(300, true));  // 0
```

Порівняйте з рішенням з уроку 03 — функція коротша і її можна перевикористати.

### 6. Function expression — функціональний вираз

Функцію можна створити як **значення** і присвоїти змінній:

```js
const formatPrice = function (amount) {
  return `${amount.toFixed(2)} грн`;
};

console.log(formatPrice(99.5)); // 99.50 грн
```

Відмінність від declaration: function expression **не можна викликати до рядка, де вона створена**:

```js
console.log(double(4)); // ❌ ReferenceError: Cannot access 'double' before initialization
const double = function (n) {
  return n * 2;
};
```

### 7. Стрілкові функції (arrow functions)

Короткий сучасний синтаксис (ES2015). У сучасному коді та React використовується **найчастіше**.

```js
// Function expression
const multiply = function (a, b) {
  return a * b;
};

// Arrow function
const multiplyArrow = (a, b) => {
  return a * b;
};

// Arrow function з неявним (implicit) return — якщо тіло складається з одного виразу
const multiplyShort = (a, b) => a * b;

console.log(multiplyShort(3, 4)); // 12
```

Варіанти синтаксису:

```js
const getRandomId = () => Math.floor(Math.random() * 1_000_000); // без параметрів — порожні дужки
const square = (n) => n * n;          // один параметр (дужки можна опустити: n => n * n,
                                      // але Prettier за замовчуванням їх ставить)
const add = (a, b) => a + b;          // кілька параметрів — дужки обов'язкові
const greet = (name = "Гість") => `Привіт, ${name}!`; // default parameters теж працюють

const getStatus = (score) => {        // кілька рядків — фігурні дужки і явний return
  if (score >= 60) return "Зараховано";
  return "Не зараховано";
};

console.log(square(5));        // 25
console.log(greet());          // Привіт, Гість!
console.log(getStatus(75));    // Зараховано
```

> ⚠️ Якщо поставили фігурні дужки — `return` обов'язковий:
>
> ```js
> const addBroken = (a, b) => { a + b };
> console.log(addBroken(2, 3)); // undefined 😱
> ```

> ⚠️ Щоб неявно повернути **об'єкт**, оберніть його в круглі дужки, інакше `{}` сприймуться як тіло функції:
>
> ```js
> const createUser = (name) => ({ name, isActive: true });
> console.log(createUser("Оля")); // { name: 'Оля', isActive: true }
> ```
>
> (Запис `{ name }` — скорочення для `{ name: name }`, детальніше в уроці 08.)

> ℹ️ Стрілкові функції відрізняються від звичайних ще й поведінкою `this` — це тема уроку 14.

**Порівняння трьох способів:**

| | Declaration | Expression | Arrow |
|---|---|---|---|
| Синтаксис | `function f() {}` | `const f = function () {}` | `const f = () => {}` |
| Виклик до оголошення | ✅ так | ❌ ні | ❌ ні |
| Неявний `return` | ❌ | ❌ | ✅ (без `{}`) |
| Де частіше використовується | Основні функції модуля | Рідше в сучасному коді | Callbacks, короткі функції, React-компоненти |

> 💡 **Практичне правило курсу:** для коротких функцій і callbacks — arrow; для «головних» функцій файлу можна і declaration. Головне — послідовність у межах проєкту.

### 8. Локальні змінні

Змінні та параметри, оголошені всередині функції, **існують лише в ній**:

```js
function calcTotal(prices) {
  let total = 0;           // локальна змінна
  for (const price of prices) {
    total += price;
  }
  return total;
}

console.log(calcTotal([100, 250, 50])); // 400
console.log(total); // ❌ ReferenceError: total is not defined
```

Функція **бачить** змінні, оголошені зовні, але краще передавати все потрібне через параметри — так функція стає незалежною і передбачуваною (див. «Чисті функції» нижче).

> ℹ️ Області видимості (scope), hoisting і замикання (closures) — тема уроку 13.

### 9. Функція як значення і callbacks

У JavaScript функція — **таке саме значення**, як число чи рядок. Її можна зберегти у змінну, покласти в масив і **передати як аргумент в іншу функцію**.

**Callback (функція зворотного виклику)** — це функція, яку ми передаємо іншій функції, щоб та викликала її «колись потім» або «для кожного елемента».

Аналогія: ви залишаєте в кафе свій номер телефону і кажете «**передзвоніть**, коли замовлення буде готове». Номер — це callback: кафе саме вирішує, коли ним скористатися.

```js
function repeat(times, action) {
  for (let i = 1; i <= times; i++) {
    action(i); // викликаємо передану функцію
  }
}

repeat(3, (n) => console.log(`Крок ${n}`));
// Крок 1
// Крок 2
// Крок 3
```

> ⚠️ Передаємо функцію **без дужок**: `repeat(3, logStep)`. Запис `repeat(3, logStep())` спочатку **викличе** `logStep` і передасть її результат (найімовірніше `undefined`).

```js
const logStep = (n) => console.log(`Крок ${n}`);
repeat(2, logStep);     // ✅ передали функцію
// repeat(2, logStep()); // ❌ TypeError: action is not a function
```

**Callback дозволяє змінювати поведінку функції, не змінюючи її код:**

```js
function calculate(a, b, operation) {
  return operation(a, b);
}

const add = (a, b) => a + b;
const multiply = (a, b) => a * b;

console.log(calculate(6, 3, add));             // 9
console.log(calculate(6, 3, multiply));        // 18
console.log(calculate(6, 3, (a, b) => a - b)); // 3  — анонімна функція «на місці»
```

Більш реальний приклад — власна функція відбору елементів масиву:

```js
function selectItems(items, shouldKeep) {
  const result = [];
  for (const item of items) {
    if (shouldKeep(item)) {
      result.push(item);
    }
  }
  return result;
}

const prices = [120, 45, 980, 300, 15];

console.log(selectItems(prices, (price) => price > 100)); // [ 120, 980, 300 ]
console.log(selectItems(prices, (price) => price < 50));  // [ 45, 15 ]
```

> 💡 Саме так влаштований метод `filter`, який ми вивчимо в уроці 07. А ще callbacks використовуються в обробниках подій (клік по кнопці), у таймерах і в асинхронному коді (урок 15).

Маленький «тизер» асинхронності — `setTimeout` викликає callback через вказану кількість мілісекунд:

```js
console.log("Замовлення прийнято");
setTimeout(() => console.log("Кур'єр виїхав 🚚"), 2000);
console.log("Чекаємо...");
// Замовлення прийнято
// Чекаємо...
// (через 2 секунди) Кур'єр виїхав 🚚
```

### 10. Чисті функції (pure functions)

**Чиста функція:**

1. При однакових аргументах **завжди** повертає однаковий результат.
2. Не має **побічних ефектів (side effects)** — не змінює нічого за своїми межами: зовнішні змінні, передані масиви, не пише в консоль, не робить запитів.

Аналогія: калькулятор. `2 + 2` завжди `4`, і калькулятор не змінює нічого навколо себе.

```js
// ✅ Чиста
const calcVat = (price) => price * 0.2;

// ❌ Нечиста — залежить від зовнішньої змінної, яка може змінитись
let vatRate = 0.2;
const calcVatImpure = (price) => price * vatRate;

// ❌ Нечиста — змінює зовнішню змінну (side effect)
let total = 0;
function addToTotal(price) {
  total += price;
}

// ❌ Нечиста — змінює переданий масив
function addItemImpure(cart, item) {
  cart.push(item);
  return cart;
}

// ✅ Чиста альтернатива — повертає НОВИЙ масив, оригінал не чіпає
function addItem(cart, item) {
  const newCart = cart.slice(); // копія (у уроці 08 — [...cart, item])
  newCart.push(item);
  return newCart;
}

const cart = ["Хліб"];
const updatedCart = addItem(cart, "Сир");
console.log(cart);        // [ 'Хліб' ]  — не змінився
console.log(updatedCart); // [ 'Хліб', 'Сир' ]
```

**Чому це важливо:**

- чисті функції легко **тестувати** — подав вхід, перевірив вихід;
- їх легко **перевикористати** і **зрозуміти** — вся інформація в параметрах;
- **React** (Модуль 2) вимагає, щоб компоненти поводилися як чисті функції і не змінювали стан напряму.

> 💡 Побічні ефекти потрібні (без `console.log`, запитів і зміни сторінки програма марна). Ідея в тому, щоб **відокремити** обчислення (чисті функції) від дій (нечисті), а не позбутися дій зовсім.

### 11. Як називати функції

Функція — це **дія**, тому назва починається з **дієслова**:

| Префікс | Що означає | Приклад |
|---|---|---|
| `get...` | Отримати значення | `getFullName`, `getCartTotal` |
| `calc...` / `calculate...` | Обчислити | `calcDiscount`, `calculateTax` |
| `format...` | Перетворити для показу | `formatPrice`, `formatDate` |
| `is...` / `has...` / `can...` | Повертає `boolean` | `isValidEmail`, `hasItems`, `canEdit` |
| `create...` | Створити новий об'єкт | `createUser`, `createTodo` |
| `add...` / `remove...` / `update...` | Змінити колекцію | `addItem`, `removeTodo` |
| `handle...` / `on...` | Обробник події (React) | `handleClick`, `onSubmit` |

```js
// ❌ Погано
function data(x) { /* ... */ }
function doStuff() { /* ... */ }
function check(p) { /* ... */ }

// ✅ Добре
function getUserById(id) { /* ... */ }
function sendWelcomeEmail(email) { /* ... */ }
function isPasswordStrong(password) { /* ... */ }
```

**Одна функція — одна задача.** Якщо назва містить «і» (`validateAndSaveAndSendEmail`) — розбийте на кілька функцій. Хороша функція зазвичай вміщується на екран (до ~20–30 рядків).

```js
const isNotEmpty = (value) => value.trim() !== "";
const isValidEmail = (email) => email.includes("@") && email.includes(".");
const isStrongPassword = (password) => password.length >= 8;

function validateSignUp(email, password) {
  if (!isNotEmpty(email) || !isNotEmpty(password)) return "Заповніть усі поля";
  if (!isValidEmail(email)) return "Некоректний email";
  if (!isStrongPassword(password)) return "Пароль має містити щонайменше 8 символів";
  return "OK";
}

console.log(validateSignUp("olha@mail.com", "12345"));     // Пароль має містити щонайменше 8 символів
console.log(validateSignUp("olha@mail.com", "secret123")); // OK
```

> ⚠️ `isValidEmail` тут навмисно спрощена для навчання. У реальних проєктах email перевіряють надійнішими способами (атрибут `type="email"` у формі, бібліотеки валідації, підтвердження листом).

## 🛠 Практика в класі

### Завдання 1. Утиліти для інтернет-магазину

Файл `shop-utils.js`. Напишіть стрілкові функції:

- `formatPrice(amount, currency = "грн")` → рядок з двома знаками після коми: `"1299.00 грн"`;
- `calcDiscount(price, percent)` → сума знижки;
- `applyDiscount(price, percent = 0)` → ціна після знижки (використайте `calcDiscount`);
- `isFreeDelivery(total)` → `true`, якщо `total >= 1000`.

Виведіть: `formatPrice(applyDiscount(1299, 15))` і `isFreeDelivery(applyDiscount(1100, 10))`.

**Очікуваний результат:**

```
1104.15 грн
false
```

<details><summary>Рішення</summary>

```js
const formatPrice = (amount, currency = "грн") => `${amount.toFixed(2)} ${currency}`;
const calcDiscount = (price, percent) => (price * percent) / 100;
const applyDiscount = (price, percent = 0) => price - calcDiscount(price, percent);
const isFreeDelivery = (total) => total >= 1000;

console.log(formatPrice(applyDiscount(1299, 15)));   // 1104.15 грн
console.log(isFreeDelivery(applyDiscount(1100, 10))); // false (990 < 1000)
console.log(formatPrice(50, "USD"));                 // 50.00 USD
```

</details>

### Завдання 2. Рефакторинг: прибираємо дублювання

Перепишіть код, винісши повторювану логіку в функцію `getUserCard(name, city, age)`, яка **повертає** рядок картки, а не виводить його. Вік — опційний: якщо не передано, виводити `вік не вказано`.

```js
// До рефакторингу
const name1 = "Оля";
const age1 = 24;
console.log("👤 " + name1 + " (" + age1 + " р.), Львів");
const name2 = "Петро";
const age2 = 31;
console.log("👤 " + name2 + " (" + age2 + " р.), Київ");
const name3 = "Ірина";
console.log("👤 " + name3 + " (вік не вказано), Одеса");
```

<details><summary>Рішення</summary>

```js
function getUserCard(name, city, age) {
  const ageText = age === undefined ? "вік не вказано" : `${age} р.`;
  return `👤 ${name} (${ageText}), ${city}`;
}

console.log(getUserCard("Оля", "Львів", 24));  // 👤 Оля (24 р.), Львів
console.log(getUserCard("Петро", "Київ", 31)); // 👤 Петро (31 р.), Київ
console.log(getUserCard("Ірина", "Одеса"));    // 👤 Ірина (вік не вказано), Одеса
```

Зверніть увагу: опційний параметр `age` стоїть останнім — так його зручно пропускати. А назва починається з `get...`, а не `print...`, бо функція повертає значення, а не друкує його.

</details>

### Завдання 3. Callbacks: обробка списку

Напишіть функцію `applyToEach(items, transform)`, яка повертає **новий** масив, де кожен елемент — результат виклику `transform(item)`. Використайте її, щоб:

1. з масиву цін `[100, 250, 80]` отримати ціни з ПДВ 20%;
2. з масиву імен `["оля", "петро"]` отримати імена з великої літери;
3. з масиву `[1, 2, 3, 4]` отримати рядки `"Пункт 1"`, `"Пункт 2"`...

**Очікуваний результат:**

```
[ 120, 300, 96 ]
[ 'Оля', 'Петро' ]
[ 'Пункт 1', 'Пункт 2', 'Пункт 3', 'Пункт 4' ]
```

<details><summary>Рішення</summary>

```js
function applyToEach(items, transform) {
  const result = [];
  for (const item of items) {
    result.push(transform(item));
  }
  return result;
}

const capitalize = (word) => word[0].toUpperCase() + word.slice(1);

console.log(applyToEach([100, 250, 80], (price) => price * 1.2)); // [ 120, 300, 96 ]
console.log(applyToEach(["оля", "петро"], capitalize));          // [ 'Оля', 'Петро' ]
console.log(applyToEach([1, 2, 3, 4], (n) => `Пункт ${n}`));
// [ 'Пункт 1', 'Пункт 2', 'Пункт 3', 'Пункт 4' ]
```

Щойно ви написали власний `map` — у наступному уроці побачите вбудований.

</details>

## ❌ Типові помилки початківців

| Помилка | Чому | Як правильно |
|---|---|---|
| Оголосили функцію, але не викликали | Оголошення не запускає код | Викликати: `myFunction()` |
| `const result = sayHi;` замість `sayHi()` | Без дужок — це сама функція, а не її результат | `sayHi()` — виклик |
| `console.log` замість `return` | Значення показали, але не повернули → `undefined` | Повертати `return`, виводити ззовні |
| Код після `return` | Він ніколи не виконається | Розмістити `return` в кінці або використати як ранній вихід |
| `(a, b) => { a + b }` | З фігурними дужками потрібен явний `return` | `(a, b) => a + b` або `{ return a + b; }` |
| `() => { name: "Оля" }` для повернення об'єкта | `{}` сприймаються як тіло функції | `() => ({ name: "Оля" })` |
| `doSomething(callback())` | Callback викликається одразу, передається результат | `doSomething(callback)` |
| Неправильний порядок аргументів | Аргументи йдуть у параметри за позицією | Дотримуватись порядку; опційні параметри — в кінці |
| Функція змінює переданий масив | Побічний ефект, неочевидні баги | Повертати новий масив (копія через `slice`) |
| Назви `func1`, `doIt`, `data` | Незрозуміло, що функція робить | Дієслово + що: `calcTotal`, `isValidEmail` |
| Одна функція на 100 рядків, що робить усе | Важко читати, тестувати, перевикористати | Розбити на кілька маленьких функцій |

## 🏠 Домашнє завдання (~4 год)

Створіть папку `js-course/lesson-06`. Кожне завдання — окремий файл, що запускається через `node`. Обчислювальні функції мають **повертати** результат, а виводити його — код, що їх викликає. Для кожної функції — щонайменше 3 виклики з різними аргументами (включно з крайніми випадками). Не використовуйте `map`/`filter`/`reduce`/`forEach`. Здайте папку архівом (або так, як домовились з викладачем). **Починаючи з уроку 10, усі домашні завдання здаватимуться через GitHub** — до того часу ми вивчимо Git.

### Завдання 1 (базовий). Бібліотека утиліт — `utils.js`

Напишіть функції (спосіб оголошення — на ваш вибір, але хоча б по одній кожного виду):

1. `getInitials(fullName)` → `"Тарас Шевченко"` → `"Т.Ш."`
2. `calcAge(birthYear, currentYear = 2026)` → вік
3. `isEven(n)` → `true` / `false`
4. `clamp(value, min, max)` → обмежує число діапазоном (`clamp(150, 0, 100)` → `100`)
5. `truncate(text, maxLength = 20)` → обрізає рядок і додає `"..."`, якщо він довший
6. `getRandomInt(min, max)` → випадкове ціле включно з межами

### Завдання 2 (базовий). Конвертер — `converter.js`

Напишіть функцію `convertCurrency(amount, from, to)`, яка конвертує між `"UAH"`, `"USD"`, `"EUR"` за фіксованими курсами (задайте константами). Використайте допоміжні функції `toUah(amount, currency)` і `fromUah(amount, currency)`. Для невідомої валюти функція повертає `null`. Результат округлюйте до 2 знаків окремою функцією `roundTo(value, digits = 2)`.

### Завдання 3 (середній). Рефакторинг попередніх ДЗ — `refactor.js`

Візьміть **два** будь-які файли з ДЗ уроків 03–05 (наприклад, `grade.js` і `cart.js`) і перепишіть їх на функції:

- кожна логічна частина — окрема функція з описовою назвою;
- немає глобальних змінних, які змінюються функціями (передавайте все через параметри);
- на початку файлу — коментар: що було до рефакторингу і що покращилось.

### Завдання 4 (середній). Чисті і нечисті — `pure.js`

1. Напишіть 6 функцій: 3 чисті і 3 нечисті (з різними видами побічних ефектів). Для кожної в коментарі поясніть, чому вона чиста або ні.
2. Для кожної нечистої напишіть чисту альтернативу.
3. Функція `removeItem(cart, itemName)` має повертати **новий** масив без елемента, не змінюючи оригінал. Доведіть це виводом обох масивів.

### Завдання 5 (⭐ просунутий). Власні методи масивів — `my-array-methods.js`

Реалізуйте **без** вбудованих `map`/`filter`/`find`/`some`/`every`/`reduce`, лише циклами і callbacks:

- `myMap(arr, callback)` — новий масив результатів `callback(item, index)`;
- `myFilter(arr, predicate)` — елементи, для яких `predicate(item)` повертає truthy;
- `myFind(arr, predicate)` — перший такий елемент або `undefined`;
- `mySome(arr, predicate)` / `myEvery(arr, predicate)` — `boolean`;
- `myReduce(arr, reducer, initialValue)` — накопичене значення.

Продемонструйте кожну функцію на масиві товарів-цін і масиві рядків (мінімум по 2 приклади). Ці функції повністю відповідатимуть темі уроку 07 — ви прийдете на нього, вже розуміючи, як методи працюють «під капотом».

**Критерії оцінювання (100 балів):**

- [ ] Усі файли запускаються без помилок; кожна функція має ≥ 3 виклики, включно з крайніми випадками — **10 балів**
- [ ] Завдання 1: 6 функцій працюють правильно, використано всі 3 способи оголошення і default parameters — **20 балів**
- [ ] Завдання 2: правильна декомпозиція на функції, обробка невідомої валюти — **15 балів**
- [ ] Завдання 3: логічний поділ на функції, немає змінюваних глобальних змінних — **15 балів**
- [ ] Завдання 4: коректні пояснення, чисті альтернативи, `removeItem` не змінює оригінал — **15 балів**
- [ ] ⭐ Завдання 5: усі 6 функцій працюють, правильно використано callbacks — **15 балів**
- [ ] Якість коду: назви з дієслів, `is/has` для boolean, `return` замість `console.log` у функціях-обчисленнях — **10 балів**

## ❓ Питання для самоперевірки

1. Навіщо потрібні функції? Що таке принцип DRY?
2. Чим параметр відрізняється від аргументу?
3. Що поверне функція, в якій немає `return`?
4. У чому різниця між `return` і `console.log` у функції?
5. Коли спрацьовує значення параметра за замовчуванням? Чи спрацює воно для `null`?
6. Назвіть три способи оголосити функцію. Яку з них можна викликати до оголошення?
7. Що поверне `const f = (x) => { x * 2 }; f(5)`? Як виправити?
8. Що таке callback? Наведіть приклад з реального застосунку.
9. Яка різниця між `run(callback)` і `run(callback())`?
10. Яка функція називається чистою? Чому `Math.random()` — не чиста?

<details><summary>Відповіді (для викладача)</summary>

1. Щоб не дублювати код, перевикористовувати логіку, давати їй ім'я і змінювати в одному місці. DRY — Don't Repeat Yourself, «не повторюйся».
2. Параметр — змінна в оголошенні функції; аргумент — конкретне значення, передане під час виклику.
3. `undefined`.
4. `console.log` лише виводить значення в консоль; `return` повертає значення в місце виклику, де його можна зберегти і використати.
5. Лише коли аргумент не передано або передано `undefined`. Для `null` — ні.
6. Function declaration, function expression, arrow function. До оголошення можна викликати лише function declaration (hoisting).
7. `undefined` — у фігурних дужках потрібен явний `return`. Виправлення: `(x) => x * 2` або `(x) => { return x * 2; }`.
8. Функція, передана як аргумент іншій функції, яка викличе її пізніше. Приклади: обробник кліку по кнопці, `setTimeout`, функція-умова для відбору товарів.
9. `run(callback)` передає саму функцію; `run(callback())` спочатку викликає її і передає результат.
10. Чиста функція при однакових аргументах завжди повертає однаковий результат і не має побічних ефектів. `Math.random()` щоразу повертає різний результат.

</details>

## 📚 Корисні ресурси

- [javascript.info: Функції (укр.)](https://uk.javascript.info/function-basics)
- [javascript.info: Функціональні вирази (укр.)](https://uk.javascript.info/function-expressions)
- [javascript.info: Стрілкові функції, основи (укр.)](https://uk.javascript.info/arrow-functions-basics)
- [MDN: Functions (guide)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions)
- [MDN: Arrow function expressions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions)
- [MDN: Default parameters](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Default_parameters)
- [MDN Glossary: Callback function](https://developer.mozilla.org/en-US/docs/Glossary/Callback_function)
- [react.dev: Keeping Components Pure](https://react.dev/learn/keeping-components-pure) — для забігання наперед: навіщо React чисті функції

**Наступний урок:** [07-array-methods.md](07-array-methods.md) — Методи масивів: map, filter, reduce та інші
