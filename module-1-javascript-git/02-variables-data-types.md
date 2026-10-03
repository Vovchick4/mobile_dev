# Урок 02. Змінні та типи даних

> **Модуль 1. Фундамент JavaScript та Git** · Аудиторно: 2 год · Самостійно: 4 год

## 🎯 Мета уроку

Навчитися зберігати дані у змінних, розрізняти основні типи даних JavaScript і впевнено працювати з рядками та числами — включно з їхніми «підводними каменями».

**Після уроку студент зможе:**

- оголошувати змінні через `const` і `let` та пояснити, чому не варто використовувати `var`;
- назвати 7 примітивних типів і визначити тип значення через `typeof`;
- пояснити різницю між `null` та `undefined`;
- створювати рядки з template literals і використовувати базові методи рядків;
- перетворювати рядки на числа і пояснити, чому `0.1 + 0.2 !== 0.3`;
- давати змінним зрозумілі імена за прийнятими правилами.

## 📋 Передумови

- Урок 01: встановлені VS Code і Node.js, вміння запускати файл через `node` і користуватися `console.log`.

## ⏱ План заняття (для викладача)

| Час | Етап | Що робимо |
|---|---|---|
| 0–10 хв | Розминка | Повторення: запуск файлу, `console.log`, питання по ДЗ |
| 10–30 хв | Змінні | Аналогія «коробки з наліпкою», `let` / `const` / `var`, правила іменування |
| 30–45 хв | Типи даних | 7 примітивів + object, `typeof`, `null` vs `undefined` |
| 45–55 хв | Практика 1 | Завдання 1 «Профіль користувача» |
| 55–60 хв | Перерва | |
| 60–80 хв | Рядки | Лапки, template literals, екранування, `length`, основні методи |
| 80–95 хв | Числа | Арифметика, `NaN`, `Infinity`, `0.1 + 0.2`, перетворення рядок → число, `toFixed`, BigInt |
| 95–115 хв | Практика 2 | Завдання 2–3 «Чек з магазину», «Форматування імені» |
| 115–120 хв | Підсумок | Відповіді на питання, пояснення ДЗ |
| | **Разом** | **120 хв (2 год)** |

## 📖 Теорія

### 1. Що таке змінна

**Змінна** — це іменоване місце в пам'яті, де зберігається значення. Уявіть **коробку з наліпкою**: на наліпці — ім'я (`userName`), всередині — значення (`"Оля"`). Коли потрібне значення, ми звертаємося до коробки за іменем.

```js
const userName = "Оля";
console.log(userName); // Оля
```

### 2. `let`, `const` і `var`

| Ключове слово | Можна змінити значення? | Коли використовувати |
|---|---|---|
| `const` | ❌ ні | **За замовчуванням** — для всього, що не перезаписується |
| `let` | ✅ так | Коли значення справді змінюється (лічильник, сума) |
| `var` | ✅ так | **Не використовуємо.** Застарілий спосіб (до 2015 року) |

```js
const appName = "ShopApp";
let cartCount = 0;

cartCount = cartCount + 1;
cartCount = cartCount + 1;
console.log(cartCount); // 2

appName = "OtherApp"; // ❌ TypeError: Assignment to constant variable.
```

> 💡 **Правило курсу:** пишіть `const` завжди. Змінюйте на `let`, тільки коли редактор або помилка підкажуть, що значення треба перезаписувати.

**Оголошення без значення.** `let` можна оголосити порожнім, `const` — ні:

```js
let selectedCity;          // значення поки немає
console.log(selectedCity); // undefined
selectedCity = "Київ";

const tax; // ❌ SyntaxError: Missing initializer in const declaration
```

**Чому не `var`?** `var` має «дивну» поведінку: його можна оголосити двічі, він «видимий» поза блоком `{ }`, і до нього можна звернутися ще до оголошення. Це породжує баги:

```js
var price = 100;
var price = 200; // жодної помилки — легко випадково перезаписати
console.log(price); // 200

let total = 100;
let total = 200; // ❌ SyntaxError: Identifier 'total' has already been declared
```

> ℹ️ Детально про області видимості (scope) і hoisting — в уроці 13. Поки що досить знати: `var` у сучасному коді не пишемо.

**Блок `{ }` і видимість.** Змінна, оголошена через `let`/`const` всередині фігурних дужок, існує лише в них:

```js
{
  const message = "Я всередині блоку";
  console.log(message); // Я всередині блоку
}
console.log(message); // ❌ ReferenceError: message is not defined
```

### 3. Як називати змінні

**Технічні правила** (порушите — буде помилка):

- ім'я складається з літер, цифр, `$` і `_`;
- **не може** починатися з цифри: `1user` ❌;
- не можна використовувати зарезервовані слова: `let`, `const`, `class`, `return`, `if`...;
- регістр важливий: `userName` і `username` — **різні** змінні.

**Домовленості** (порушите — код працюватиме, але колеги засмутяться):

| Стиль | Де використовується | Приклад |
|---|---|---|
| `camelCase` | Звичайні змінні та функції | `userName`, `totalPrice`, `isLoggedIn` |
| `UPPER_SNAKE_CASE` | Справжні константи, відомі до запуску | `MAX_ITEMS`, `API_URL`, `VAT_RATE` |
| `PascalCase` | Класи та React-компоненти (пізніше) | `UserCard`, `TodoList` |

```js
// ❌ Погано
const a = 1500;
const x = "Київ";
const data2 = true;

// ✅ Добре
const monthlySalary = 1500;
const deliveryCity = "Київ";
const isPremiumUser = true; // булеві — з is/has/can
```

> 💡 Ім'я — англійською, зрозуміле без коментаря. Краще довге `discountPercent`, ніж коротке `dp`.

### 4. Типи даних

У JavaScript **8 типів даних**: 7 примітивних і один складний — `object`.

| Тип | Приклад | Опис |
|---|---|---|
| `string` | `"Привіт"`, `'a'`, `` `hi` `` | Текст |
| `number` | `42`, `3.14`, `-7`, `NaN`, `Infinity` | Будь-які числа (цілі й дробові) |
| `bigint` | `9007199254740993n` | Дуже великі цілі числа |
| `boolean` | `true`, `false` | Логічне так/ні |
| `undefined` | `undefined` | «Значення ще не присвоєно» |
| `null` | `null` | «Значення навмисно порожнє» |
| `symbol` | `Symbol("id")` | Унікальний ідентифікатор (рідко потрібен на старті) |
| `object` | `{ name: "Оля" }`, `[1, 2, 3]` | Складні структури (масиви — урок 05, об'єкти — урок 08) |

**Примітив** — це просте, «неподільне» значення. Об'єкт — це «контейнер», що містить інші значення.

### 5. Оператор `typeof`

`typeof` повертає рядок з назвою типу:

```js
console.log(typeof "Оля");      // string
console.log(typeof 25);         // number
console.log(typeof 3.5);        // number
console.log(typeof 10n);        // bigint
console.log(typeof true);       // boolean
console.log(typeof undefined);  // undefined
console.log(typeof Symbol());   // symbol
console.log(typeof { a: 1 });   // object
console.log(typeof [1, 2]);     // object  ← масив теж об'єкт
console.log(typeof null);       // object  ← історична помилка мови!
console.log(typeof console.log); // function
```

> ⚠️ `typeof null === "object"` — це баг першої версії JavaScript (1995), який не виправляють, щоб не зламати старі сайти. Щоб перевірити на `null`, пишіть `value === null`.

> 💡 Щоб перевірити, чи значення — масив, використовуйте `Array.isArray([1, 2])` → `true`.

### 6. `null` vs `undefined`

Обидва означають «немає значення», але з різним змістом:

| | `undefined` | `null` |
|---|---|---|
| Хто ставить | Зазвичай **сам JavaScript** | **Програміст** навмисно |
| Зміст | «Ще не задано / не існує» | «Порожньо, і це свідомо» |
| `typeof` | `"undefined"` | `"object"` (баг) |

Аналогія: анкета на сайті.

- Поле «По батькові» **ще не заповнене** → `undefined`.
- Користувач поставив галочку «Не маю по батькові» → `null`.

```js
let middleName;
console.log(middleName); // undefined — JS сам поставив

let avatarUrl = null;    // ми свідомо кажемо: аватара немає
console.log(avatarUrl);  // null

// Пізніше користувач завантажив фото:
avatarUrl = "https://example.com/avatar.png";
```

> 💡 Не присвоюйте `undefined` вручну. Якщо хочете сказати «порожньо» — використовуйте `null`.

### 7. Рядки (string)

**Три види лапок:**

```js
const single = 'Привіт';
const double = "Привіт";
const backticks = `Привіт`; // зворотні лапки (backticks) — клавіша під Esc
```

Одинарні й подвійні — однакові. Оберіть один стиль (ми використовуємо `"..."`). Зворотні лапки — особливі: це **template literals** (шаблонні рядки).

**Template literals** дозволяють вставляти значення через `${...}` і писати багаторядковий текст:

```js
const productName = "Навушники";
const price = 1299;
const quantity = 2;

// Старий спосіб — конкатенація (склеювання) через +
const oldWay = "Товар: " + productName + ", сума: " + price * quantity + " грн";

// Сучасний спосіб — template literal
const newWay = `Товар: ${productName}, сума: ${price * quantity} грн`;

console.log(newWay); // Товар: Навушники, сума: 2598 грн

const receipt = `
Чек
----
${productName} × ${quantity}
Разом: ${price * quantity} грн
`;
console.log(receipt);
```

Усередині `${ }` можна писати будь-який вираз: змінну, обчислення, виклик функції.

**Екранування** спецсимволів через `\`:

```js
console.log("Він сказав: \"Привіт\"");   // Він сказав: "Привіт"
console.log('It\'s OK');                 // It's OK
console.log("Рядок 1\nРядок 2");          // \n — перенесення рядка
console.log("Ім'я\tВік");                // \t — табуляція
console.log(`Апостроф ' і "лапки" без проблем`);
```

**Довжина і доступ до символів:**

```js
const city = "Одеса";
console.log(city.length);   // 5
console.log(city[0]);       // О  ← нумерація з 0!
console.log(city[city.length - 1]); // а
console.log(city.at(-1));   // а  ← сучасний спосіб взяти останній символ
console.log(city[10]);      // undefined
```

**Корисні методи рядків** (метод — це «вбудована дія», викликається через крапку):

```js
const rawEmail = "  Olha.Petrenko@Gmail.com  ";

console.log(rawEmail.trim());                 // "Olha.Petrenko@Gmail.com"
console.log(rawEmail.trim().toLowerCase());   // "olha.petrenko@gmail.com"
console.log("київ".toUpperCase());            // "КИЇВ"

const title = "JavaScript для початківців";
console.log(title.includes("Script"));        // true
console.log(title.startsWith("Java"));        // true
console.log(title.endsWith("ців"));           // true
console.log(title.indexOf("для"));            // 11  (позиція початку)
console.log(title.indexOf("Python"));         // -1  (не знайдено)

console.log(title.slice(0, 10));              // "JavaScript"  (з 0 до 10, не включно)
console.log(title.slice(-11));                // "початківців" (11 символів з кінця)

console.log("ha".repeat(3));                  // "hahaha"
console.log("7".padStart(3, "0"));            // "007"  — зручно для номерів замовлень
console.log("a-b-c".replaceAll("-", "/"));    // "a/b/c"
```

> ⚠️ **Рядки незмінні (immutable).** Методи не змінюють оригінал, а повертають **новий** рядок:
>
> ```js
> let name = "оля";
> name.toUpperCase();
> console.log(name);       // "оля" — не змінився!
> name = name.toUpperCase();
> console.log(name);       // "ОЛЯ"
> ```

### 8. Числа (number) та їхні особливості

У JS один тип `number` і для цілих, і для дробових чисел. Дробова частина — через **крапку**.

```js
const price = 199.99;
const quantity = 3;
const bigNumber = 1_000_000; // нижнє підкреслення — для читабельності, = 1000000

console.log(price * quantity); // 599.97
console.log(10 / 4);           // 2.5
console.log(10 % 4);           // 2   — остача від ділення
console.log(2 ** 10);          // 1024 — піднесення до степеня
```

**Особливі значення:**

```js
console.log(10 / 0);          // Infinity
console.log(-10 / 0);         // -Infinity
console.log("abc" * 2);       // NaN  (Not a Number — «не число»)
console.log(typeof NaN);      // number  ← іронічно, але так
console.log(NaN === NaN);     // false ← NaN не дорівнює навіть сам собі!
console.log(Number.isNaN(NaN)); // true ← правильний спосіб перевірки
```

> ⚠️ `NaN` «заражає» обчислення: `NaN + 5` → `NaN`. Якщо в кінці отримали `NaN` — шукайте, де в обчислення потрапив не-числовий рядок або `undefined`.

**Неточність дробових чисел:**

```js
console.log(0.1 + 0.2);          // 0.30000000000000004
console.log(0.1 + 0.2 === 0.3);  // false
```

Чому? Комп'ютер зберігає числа у двійковій системі, а `0.1` у ній — нескінченний дріб (як `1/3 = 0.333...` у десятковій). Так працюють майже всі мови програмування (стандарт IEEE 754).

Як жити з цим:

```js
// 1) Округлювати для показу
const total = 0.1 + 0.2;
console.log(total.toFixed(2));                 // "0.30" — увага, це РЯДОК
console.log(Math.round(total * 100) / 100);    // 0.3 — число

// 2) Гроші рахувати в копійках (цілих числах)
const priceInKopecks = 1999;   // 19.99 грн
const sumInKopecks = priceInKopecks * 3; // 5997
console.log(`${sumInKopecks / 100} грн`);  // 59.97 грн
```

**Межа точності цілих чисел:**

```js
console.log(Number.MAX_SAFE_INTEGER);        // 9007199254740991
console.log(9007199254740992 === 9007199254740993); // true (!) — точність втрачено

// Для таких чисел — BigInt (суфікс n)
const hugeId = 9007199254740993n;
console.log(hugeId + 1n);   // 9007199254740994n
// console.log(hugeId + 1); // ❌ TypeError: Cannot mix BigInt and other types
```

**Об'єкт `Math`** — вбудовані математичні функції:

```js
console.log(Math.round(4.5));   // 5
console.log(Math.floor(4.9));   // 4  — вниз
console.log(Math.ceil(4.1));    // 5  — вгору
console.log(Math.max(3, 9, 1)); // 9
console.log(Math.min(3, 9, 1)); // 1
console.log(Math.abs(-7));      // 7
console.log(Math.random());     // випадкове число від 0 (включно) до 1 (не включно)
```

### 9. Перетворення рядка в число і навпаки

Дані з форм, полів вводу та URL завжди приходять **рядками**. Перед обчисленнями їх треба перетворити.

```js
const inputValue = "25";  // наприклад, з поля «Кількість»

console.log(inputValue + 5);          // "255" ← склеювання рядків!
console.log(Number(inputValue) + 5);  // 30   ← правильно

console.log(Number("12.5"));    // 12.5
console.log(Number(""));        // 0    ← увага!
console.log(Number("12px"));    // NaN  — Number суворий
console.log(parseInt("12px"));  // 12   — читає цифри до першого «не-числа»
console.log(parseFloat("3.75kg")); // 3.75
console.log(parseInt("abc"));   // NaN

// Число → рядок
const age = 30;
console.log(String(age));       // "30"
console.log(age.toString());    // "30"
console.log(`${age}`);          // "30"
```

> 💡 `Number()` — для перетворення «чистих» рядків-чисел; `parseInt` / `parseFloat` — коли в рядку є «хвіст» (`"12px"`, `"3.5kg"`). Детальніше про автоматичне перетворення типів — в уроці 03.

### 10. Boolean

Лише два значення: `true` і `false`. Використовуються для умов (урок 03).

```js
const isLoggedIn = true;
const hasDiscount = false;
const isAdult = 20 >= 18;     // результат порівняння — boolean
console.log(isAdult);         // true
console.log(typeof isAdult);  // boolean
```

## 🛠 Практика в класі

### Завдання 1. Профіль користувача

Створіть файл `profile.js`. Оголосіть змінні для профілю користувача: ім'я, прізвище, вік, місто, чи підтверджено email, аватар (поки відсутній), дата останнього входу (ще не відома — просто оголосіть без значення). Виведіть кожну змінну разом із її типом.

**Очікуваний результат:**

```
Оля string
Петренко string
24 number
Львів string
true boolean
null object
undefined undefined
```

<details><summary>Рішення</summary>

```js
// profile.js
const firstName = "Оля";
const lastName = "Петренко";
const age = 24;
const city = "Львів";
const isEmailVerified = true;
const avatarUrl = null;   // аватара свідомо немає
let lastLoginAt;          // ще не знаємо — undefined

console.log(firstName, typeof firstName);
console.log(lastName, typeof lastName);
console.log(age, typeof age);
console.log(city, typeof city);
console.log(isEmailVerified, typeof isEmailVerified);
console.log(avatarUrl, typeof avatarUrl);
console.log(lastLoginAt, typeof lastLoginAt);
```

</details>

### Завдання 2. Чек з магазину

Створіть `receipt.js`. Ціни приходять з форми як рядки:

```js
const coffeePrice = "54.90";
const croissantPrice = "42.50";
const coffeeQty = "2";
const croissantQty = "3";
const discountPercent = 10;
```

Порахуйте суму без знижки, розмір знижки і суму до сплати. Виведіть чек через template literal, суми — з двома знаками після коми.

**Очікуваний результат:**

```
Кава × 2: 109.80 грн
Круасан × 3: 127.50 грн
Сума: 237.30 грн
Знижка 10%: -23.73 грн
До сплати: 213.57 грн
```

<details><summary>Рішення</summary>

```js
// receipt.js
const coffeePrice = "54.90";
const croissantPrice = "42.50";
const coffeeQty = "2";
const croissantQty = "3";
const discountPercent = 10;

const coffeeTotal = Number(coffeePrice) * Number(coffeeQty);
const croissantTotal = Number(croissantPrice) * Number(croissantQty);
const subtotal = coffeeTotal + croissantTotal;
const discount = (subtotal * discountPercent) / 100;
const total = subtotal - discount;

console.log(`Кава × ${coffeeQty}: ${coffeeTotal.toFixed(2)} грн`);
console.log(`Круасан × ${croissantQty}: ${croissantTotal.toFixed(2)} грн`);
console.log(`Сума: ${subtotal.toFixed(2)} грн`);
console.log(`Знижка ${discountPercent}%: -${discount.toFixed(2)} грн`);
console.log(`До сплати: ${total.toFixed(2)} грн`);
```

</details>

### Завдання 3. Форматування імені та email

Користувач ввів дані «як вийшло»:

```js
const rawName = "   оЛЕНА   ";
const rawEmail = "  Olena.K@UKR.NET ";
```

Отримайте:

- ім'я з великої літери, решта — малі: `Олена`;
- email без пробілів у нижньому регістрі: `olena.k@ukr.net`;
- ініціал і довжину імені: `Ініціал: О, довжина: 5`.

<details><summary>Рішення</summary>

```js
const rawName = "   оЛЕНА   ";
const rawEmail = "  Olena.K@UKR.NET ";

const trimmedName = rawName.trim();
const name = trimmedName[0].toUpperCase() + trimmedName.slice(1).toLowerCase();
const email = rawEmail.trim().toLowerCase();

console.log(name);  // Олена
console.log(email); // olena.k@ukr.net
console.log(`Ініціал: ${name[0]}, довжина: ${name.length}`); // Ініціал: О, довжина: 5
```

</details>

## ❌ Типові помилки початківців

| Помилка | Чому | Як правильно |
|---|---|---|
| `let` для всього підряд | Звичка або «про всяк випадок» | `const` за замовчуванням, `let` — лише коли значення змінюється |
| `const total; total = 5;` | `const` вимагає значення одразу | `const total = 5;` або `let total;` |
| `"5" + 3` → `"53"` і подив | `+` з рядком склеює, а не додає | Перетворити: `Number("5") + 3` |
| `name.toUpperCase();` без присвоєння | Рядки незмінні, метод повертає новий рядок | `name = name.toUpperCase();` або нова змінна |
| `typeof value === "null"` | `typeof null` повертає `"object"` | `value === null` |
| `if (x === NaN)` | `NaN` не дорівнює нічому, навіть собі | `Number.isNaN(x)` |
| Порівняння `0.1 + 0.2 === 0.3` | Неточність дробових чисел | Округлити або рахувати в цілих (копійках) |
| `"Привіт, ${name}"` у звичайних лапках | Інтерполяція працює лише в backticks | `` `Привіт, ${name}` `` |
| Змінні `a`, `x`, `data1` | Поспіх | Описові імена в camelCase: `userAge`, `cartTotal` |
| `str[str.length]` для останнього символу | Індекси з 0, останній — `length - 1` | `str[str.length - 1]` або `str.at(-1)` |

## 🏠 Домашнє завдання (~4 год)

Створіть папку `js-course/lesson-02`, кожне завдання — окремий файл. Кожен файл має запускатися через `node` без помилок. Здайте папку архівом (або так, як домовились з викладачем).

### Завдання 1 (базовий). Картка товару — `product.js`

Оголосіть змінні для товару інтернет-магазину: назва, бренд, ціна, стара ціна, кількість на складі, чи є в наявності, рейтинг, промокод (відсутній — `null`). Виведіть картку товару одним template literal (багаторядковим), а також тип кожної змінної. Порахуйте і виведіть знижку у відсотках, округлену до цілого.

### Завдання 2 (базовий). Конвертер температури — `temperature.js`

Температура приходить рядком: `const input = "23.5"`. Виведіть температуру у Фаренгейтах (`F = C × 9/5 + 32`) з одним знаком після коми: `23.5°C = 74.3°F`. Перевірте роботу на `"-40"`, `"0"`, `"100"` (змінюючи значення змінної). Додатково: що буде, якщо `input = "abc"`? Опишіть у коментарі.

### Завдання 3 (середній). Генератор username — `username.js`

Дано `const fullName = "  тарас ШЕВЧЕНКО  "` і `const birthYear = 1814`. Отримайте:

- `Тарас Шевченко` (кожне слово з великої);
- username у форматі `t.shevchenko1814` — для цього вручну задайте латиницею `const latinFirst = "taras"` і `const latinLast = "shevchenko"`, але регістр і склеювання робіть методами;
- номер замовлення: `const orderNumber = 42` → `ORD-00042` (через `padStart`).

> Підказка: розділити рядок на слова зручно через `indexOf(" ")` і `slice`. (Метод `split` вивчимо в уроці 05.)

### Завдання 4 (середній). Числові пастки — `number-quirks.js`

Для кожного виразу **спочатку запишіть у коментарі свій прогноз**, потім запустіть і допишіть фактичний результат та пояснення (1 речення):

```js
console.log(0.1 + 0.2);
console.log(0.1 * 3);
console.log(Number(""));
console.log(Number(" 42 "));
console.log(parseInt("08.5 грн"));
console.log("10" / "2");
console.log("10" + "2");
console.log(10 / 0);
console.log(typeof NaN);
console.log(Number.MAX_SAFE_INTEGER + 2);
console.log((1.005).toFixed(2));
```

### Завдання 5 (⭐ просунутий). Розбивка суми на купюри — `atm.js`

Банкомат видає купюри 500, 200, 100 і 50 грн. Дано `const amount = 1850`. Використовуючи лише `Math.floor` і `%` (без умов і циклів), порахуйте, скільки купюр кожного номіналу видати (жадібно — спершу найбільші). Виведіть результат і залишок, який неможливо видати.

```
500 грн × 3
200 грн × 1
100 грн × 1
50 грн × 1
Не видано: 0 грн
```

**Критерії оцінювання (100 балів):**

- [ ] Усі файли запускаються без помилок — **10 балів**
- [ ] Завдання 1: правильні типи даних, `null` використано за призначенням, template literal — **20 балів**
- [ ] Завдання 2: коректне перетворення рядка в число, формула, форматування — **15 балів**
- [ ] Завдання 3: методи рядків, `padStart`, правильний результат — **20 балів**
- [ ] Завдання 4: прогнози + пояснення до кожного виразу — **15 балів**
- [ ] ⭐ Завдання 5: правильна логіка через `Math.floor` і `%` — **10 балів**
- [ ] Якість коду: `const` за замовчуванням, зрозумілі імена в camelCase, без `var` — **10 балів**

## ❓ Питання для самоперевірки

1. Чим `const` відрізняється від `let`? Що обирати за замовчуванням?
2. Чому в сучасному коді не використовують `var`?
3. Назвіть 7 примітивних типів даних JavaScript.
4. Що поверне `typeof null` і чому?
5. У чому різниця між `null` і `undefined`? Наведіть приклад з реального застосунку.
6. Що виведе `` `Сума: ${2 + 3}` `` і що виведе `"Сума: ${2 + 3}"`?
7. Чому `0.1 + 0.2 !== 0.3` і як з цим працювати при розрахунку грошей?
8. Як перевірити, що значення — `NaN`?
9. Яка різниця між `Number("12px")` і `parseInt("12px")`?
10. Чому `name.toUpperCase()` не змінює змінну `name`?

<details><summary>Відповіді (для викладача)</summary>

1. `const` не можна перезаписати, `let` — можна. За замовчуванням — `const`.
2. `var` дозволяє повторне оголошення, не обмежений блоком `{}` і «підіймається» (hoisting), що породжує важковловимі баги. `let`/`const` позбавлені цих проблем.
3. `string`, `number`, `bigint`, `boolean`, `undefined`, `null`, `symbol`.
4. `"object"` — історична помилка першої реалізації мови, збережена для зворотної сумісності.
5. `undefined` — значення не присвоєне (JS ставить сам); `null` — навмисна порожнеча, яку ставить програміст. Приклад: незаповнене поле анкети — `undefined`; користувач видалив аватар — `avatarUrl = null`.
6. Перший — `Сума: 5`; другий — буквально `Сума: ${2 + 3}`, бо інтерполяція працює лише у зворотних лапках.
7. Числа зберігаються у двійковому форматі IEEE 754, де `0.1` не можна представити точно. Гроші рахують у цілих копійках або округлюють результат (`toFixed`, `Math.round`).
8. `Number.isNaN(value)`. Порівняння `=== NaN` завжди `false`.
9. `Number` перетворює весь рядок і повертає `NaN`, якщо є зайві символи; `parseInt` читає цифри з початку до першого не-числового символу → `12`.
10. Рядки незмінні; метод повертає новий рядок, який треба присвоїти.

</details>

## 📚 Корисні ресурси

- [javascript.info: Змінні (укр.)](https://uk.javascript.info/variables)
- [javascript.info: Типи даних (укр.)](https://uk.javascript.info/types)
- [javascript.info: Рядки (укр.)](https://uk.javascript.info/string)
- [javascript.info: Числа (укр.)](https://uk.javascript.info/number)
- [MDN: Grammar and types](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Grammar_and_types)
- [MDN: Template literals](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals)
- [MDN: String — методи](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)
- [MDN: typeof](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/typeof)

**Наступний урок:** [03-operators-conditions.md](03-operators-conditions.md) — Оператори, приведення типів та умови
