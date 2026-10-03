# Урок 05. Масиви: основи

> **Модуль 1. Фундамент JavaScript та Git** · Аудиторно: 2 год · Самостійно: 4 год

## 🎯 Мета уроку

Навчитися зберігати списки даних у масивах, додавати, видаляти, шукати й перебирати елементи — тобто робити все, що потрібно для списку задач, кошика чи плейліста.

**Після уроку студент зможе:**

- створювати масиви та звертатися до елементів за індексом (включно з `at(-1)`);
- додавати і видаляти елементи через `push`, `pop`, `shift`, `unshift`, `splice`;
- отримувати частину масиву через `slice` і розрізняти методи, що змінюють і не змінюють масив;
- шукати елементи через `includes` та `indexOf`;
- перетворювати рядок на масив і назад через `split` та `join`;
- перебирати масив циклами `for` і `for...of` та накопичувати результат.

## 📋 Передумови

- Урок 02: змінні, типи даних, рядки.
- Урок 04: цикли `for`, `for...of`, `break`/`continue`.

## ⏱ План заняття (для викладача)

| Час | Етап | Що робимо |
|---|---|---|
| 0–10 хв | Розминка | Розбір ДЗ по циклах (FizzBuzz, календар) |
| 10–25 хв | Що таке масив | Створення, індекси, `length`, `at()`, зміна елементів, `const` і масиви |
| 25–45 хв | Додавання та видалення | `push` / `pop` / `shift` / `unshift`, стек і черга |
| 45–55 хв | `slice` і `splice` | Різниця між «вирізати копію» і «змінити оригінал» |
| 55–60 хв | Перерва | |
| 60–70 хв | Пошук | `includes`, `indexOf`, `lastIndexOf` |
| 70–80 хв | Рядок ↔ масив | `split`, `join` |
| 80–90 хв | Перебір і посилання | `for`, `for...of`, накопичення, копія vs посилання, двовимірні масиви |
| 90–115 хв | Практика | Завдання 1–3: Todo-список, плейліст, теги |
| 115–120 хв | Підсумок | Питання, пояснення ДЗ |
| | **Разом** | **120 хв (2 год)** |

## 📖 Теорія

### 1. Що таке масив

**Масив (array)** — це упорядкований список значень. Уявіть **полицю з пронумерованими комірками**: у кожній комірці лежить один предмет, а номер комірки — це **індекс**. Нумерація починається з **нуля**.

```
 індекс:    0          1           2
         ┌────────┬───────────┬──────────┐
 cart =  │ "Хліб" │ "Молоко"  │ "Сир"    │
         └────────┴───────────┴──────────┘
 length = 3
```

Без масиву довелося б створювати `item1`, `item2`, `item3`... і ніяк не можна було б перебрати їх циклом.

### 2. Створення масиву

```js
const cart = ["Хліб", "Молоко", "Сир"];   // масив рядків
const prices = [32.5, 45, 120];            // масив чисел
const emptyList = [];                      // порожній масив
const mixed = ["Оля", 25, true, null];     // можна змішувати типи, але краще не треба

console.log(cart);           // [ 'Хліб', 'Молоко', 'Сир' ]
console.log(typeof cart);    // object
console.log(Array.isArray(cart)); // true ← правильна перевірка «чи це масив»
```

> 💡 Тримайте в одному масиві значення **одного типу** (лише назви, лише ціни). Так з масивом простіше працювати, а TypeScript (Модуль 2) саме цього і вимагатиме.

> ⚠️ Уникайте `new Array(3)` — створить масив з 3 «порожніх дірок», а не `[3]`. Завжди використовуйте літерал `[...]`.

### 3. Індекси, `length` і `at()`

```js
const playlist = ["Intro", "Summer", "Night Drive", "Outro"];

console.log(playlist[0]);       // Intro       — перший
console.log(playlist[2]);       // Night Drive
console.log(playlist[10]);      // undefined   — такого індексу немає (без помилки!)
console.log(playlist.length);   // 4

// Останній елемент
console.log(playlist[playlist.length - 1]); // Outro — класичний спосіб
console.log(playlist.at(-1));               // Outro — сучасний спосіб (ES2022)
console.log(playlist.at(-2));               // Night Drive
```

**Зміна елемента за індексом:**

```js
const todos = ["Купити хліб", "Прибрати", "Вивчити JS"];
todos[1] = "Прибрати в кімнаті";
console.log(todos); // [ 'Купити хліб', 'Прибрати в кімнаті', 'Вивчити JS' ]
```

**`const` і масиви.** `const` забороняє **перепризначити змінну**, але не забороняє **змінювати вміст** масиву:

```js
const tags = ["js"];
tags.push("react");     // ✅ можна — змінюємо вміст
tags[0] = "javascript"; // ✅ можна
console.log(tags);      // [ 'javascript', 'react' ]

tags = ["vue"];         // ❌ TypeError: Assignment to constant variable.
```

Аналогія: `const` — це **наліпка, приклеєна до конкретної полиці**. Переклеїти наліпку на іншу полицю не можна, а от переставляти предмети на полиці — можна.

### 4. Додавання та видалення: `push`, `pop`, `shift`, `unshift`

| Метод | Що робить | Де | Повертає |
|---|---|---|---|
| `push(x)` | Додає | В **кінець** | Нову довжину |
| `pop()` | Видаляє | З **кінця** | Видалений елемент |
| `unshift(x)` | Додає | На **початок** | Нову довжину |
| `shift()` | Видаляє | З **початку** | Видалений елемент |

```js
const cart = ["Хліб"];

cart.push("Молоко");          // ["Хліб", "Молоко"]
cart.push("Сир", "Яблука");   // можна кілька одразу
console.log(cart);            // [ 'Хліб', 'Молоко', 'Сир', 'Яблука' ]

const lastItem = cart.pop();
console.log(lastItem);        // Яблука
console.log(cart);            // [ 'Хліб', 'Молоко', 'Сир' ]

cart.unshift("Вода");
console.log(cart);            // [ 'Вода', 'Хліб', 'Молоко', 'Сир' ]

const firstItem = cart.shift();
console.log(firstItem);       // Вода
console.log(cart);            // [ 'Хліб', 'Молоко', 'Сир' ]

const newLength = cart.push("Масло");
console.log(newLength);       // 4
```

Два класичні патерни:

- **Стек (stack)** — «стопка тарілок»: кладемо зверху, беремо зверху. `push` + `pop`. Приклад — історія «Скасувати дію» (Undo).
- **Черга (queue)** — «черга в касу»: стаємо в кінець, обслуговують з початку. `push` + `shift`. Приклад — черга відтворення треків, черга сповіщень.

```js
// Черга треків
const queue = ["Track A", "Track B", "Track C"];
const nowPlaying = queue.shift();
console.log(`Зараз грає: ${nowPlaying}`);  // Зараз грає: Track A
console.log(`Далі: ${queue[0]}`);           // Далі: Track B
queue.push("Track D");                      // користувач додав трек у кінець черги
```

> 💡 `shift`/`unshift` на дуже великих масивах повільніші за `push`/`pop`, бо мусять «пересунути» всі індекси. Для навчальних задач це неважливо.

### 5. `slice` — вирізати копію (не змінює оригінал)

`slice(start, end)` повертає **новий** масив з елементами від `start` **до** `end` (не включно). Оригінал не змінюється.

```js
const products = ["Ноутбук", "Мишка", "Клавіатура", "Монітор", "Навушники"];

console.log(products.slice(1, 3));  // [ 'Мишка', 'Клавіатура' ]
console.log(products.slice(2));     // [ 'Клавіатура', 'Монітор', 'Навушники' ] — до кінця
console.log(products.slice(-2));    // [ 'Монітор', 'Навушники' ] — 2 останні
console.log(products.slice(0, 3));  // перші 3 — «топ-3» або пагінація

const copy = products.slice();      // повна копія масиву
console.log(products.length);       // 5 — оригінал не змінився
```

### 6. `splice` — змінити масив «на місці»

`splice(start, deleteCount, ...items)` — універсальний метод: **видаляє**, **вставляє** або **замінює** елементи. **Змінює оригінал** і повертає масив видалених елементів.

```js
const todos = ["Прокинутись", "Зарядка", "Сніданок", "Робота"];

// Видалити 1 елемент з індексу 1
const removed = todos.splice(1, 1);
console.log(removed); // [ 'Зарядка' ]
console.log(todos);   // [ 'Прокинутись', 'Сніданок', 'Робота' ]

// Вставити без видалення (deleteCount = 0)
todos.splice(1, 0, "Кава", "Душ");
console.log(todos);   // [ 'Прокинутись', 'Кава', 'Душ', 'Сніданок', 'Робота' ]

// Замінити 1 елемент
todos.splice(4, 1, "Навчання");
console.log(todos);   // [ 'Прокинутись', 'Кава', 'Душ', 'Сніданок', 'Навчання' ]
```

**`slice` vs `splice`** — їх постійно плутають:

| | `slice` | `splice` |
|---|---|---|
| Змінює оригінал? | ❌ ні | ✅ так |
| Аргументи | `(start, end)` — **кінцевий індекс** | `(start, deleteCount, ...items)` — **кількість** |
| Повертає | Новий масив-копію частини | Масив **видалених** елементів |
| Аналогія | Сфотографувати частину полиці | Взяти предмети з полиці / покласти нові |

> 💡 У ES2023 з'явилися **незмінні** версії методів: `toSpliced()`, `with(index, value)`, `toReversed()`, `toSorted()`. Вони повертають новий масив і не чіпають оригінал. Це особливо корисно в React (Модуль 2), де стан не можна змінювати напряму.
>
> ```js
> const items = ["a", "b", "c"];
> const updated = items.with(1, "B");
> console.log(items);   // [ 'a', 'b', 'c' ]
> console.log(updated); // [ 'a', 'B', 'c' ]
> ```

### 7. Пошук: `includes`, `indexOf`, `lastIndexOf`

```js
const cart = ["Хліб", "Молоко", "Сир", "Молоко"];

console.log(cart.includes("Сир"));       // true  — чи є такий елемент
console.log(cart.includes("Кава"));      // false

console.log(cart.indexOf("Молоко"));     // 1  — індекс першого входження
console.log(cart.lastIndexOf("Молоко")); // 3  — індекс останнього
console.log(cart.indexOf("Кава"));       // -1 — не знайдено
```

**Коли що:**

- треба відповідь «так/ні» → `includes`;
- треба позиція (щоб видалити чи замінити) → `indexOf`.

```js
// Видалити товар за назвою
const itemToRemove = "Сир";
const index = cart.indexOf(itemToRemove);
if (index !== -1) {
  cart.splice(index, 1);
}
console.log(cart); // [ 'Хліб', 'Молоко', 'Молоко' ]
```

> ⚠️ Не пишіть `if (cart.indexOf("Хліб"))` — для першого елемента `indexOf` поверне `0`, а це falsy! Правильно: `if (cart.indexOf("Хліб") !== -1)` або просто `if (cart.includes("Хліб"))`.

Пошук **чутливий до регістру і типу** (порівняння через `===`):

```js
console.log(["React", "Vue"].includes("react")); // false
console.log([1, 2, 3].includes("2"));            // false
console.log([NaN].includes(NaN));                // true  (includes вміє знаходити NaN)
console.log([NaN].indexOf(NaN));                 // -1    (а indexOf — ні)
```

> ℹ️ Пошук за умовою («перший товар дорожчий за 500») робиться через `find`, `findIndex`, `some` — це урок 07.

### 8. Рядок ↔ масив: `split` і `join`

`split(separator)` — розрізає **рядок** на масив. `join(separator)` — склеює **масив** у рядок.

```js
const tagsInput = "javascript,react,typescript";
const tags = tagsInput.split(",");
console.log(tags); // [ 'javascript', 'react', 'typescript' ]

console.log(tags.join(" · "));  // javascript · react · typescript
console.log(tags.join());       // javascript,react,typescript — за замовчуванням кома
console.log(tags.join(""));     // javascriptreacttypescript

// Рядок на окремі слова
const sentence = "Вчу JavaScript щодня";
const words = sentence.split(" ");
console.log(words);         // [ 'Вчу', 'JavaScript', 'щодня' ]
console.log(words.length);  // 3 — кількість слів

// Рядок на символи
console.log("Київ".split("")); // [ 'К', 'и', 'ї', 'в' ]
```

Поєднуючи `split` і `join`, можна робити корисні перетворення:

```js
// Slug для URL: "Мій перший пост" → "мій-перший-пост"
const title = "Мій перший пост";
const slug = title.toLowerCase().split(" ").join("-");
console.log(slug); // мій-перший-пост

// Розвернути рядок
console.log("abc".split("").reverse().join("")); // cba
```

> ⚠️ `"".split(",")` повертає `[""]` — масив з одним порожнім рядком, а не порожній масив. Перевіряйте порожній ввід окремо.

### 9. Перебір масиву

**`for...of`** — коли потрібні лише значення (найчастіше):

```js
const prices = [120, 45.5, 300, 89];
let total = 0;

for (const price of prices) {
  total += price;
}
console.log(`Сума: ${total} грн`); // Сума: 554.5 грн
```

**Класичний `for`** — коли потрібен індекс або треба йти в зворотному напрямку:

```js
const todos = ["Купити хліб", "Прибрати", "Вивчити масиви"];

for (let i = 0; i < todos.length; i++) {
  console.log(`${i + 1}. ${todos[i]}`);
}
// 1. Купити хліб
// 2. Прибрати
// 3. Вивчити масиви
```

**Типові задачі з перебором** (поки без `map`/`filter`/`reduce` — їх вивчимо в уроці 07, і ви побачите, наскільки коротшим стане код):

```js
const temperatures = [12, 18, 7, 21, 15, 9];

// Максимум
let max = temperatures[0];
for (const t of temperatures) {
  if (t > max) {
    max = t;
  }
}
console.log(`Максимум: ${max}`); // Максимум: 21

// Середнє
let sum = 0;
for (const t of temperatures) {
  sum += t;
}
console.log(`Середня: ${(sum / temperatures.length).toFixed(1)}`); // Середня: 13.7

// Новий масив з тих, що відповідають умові
const warmDays = [];
for (const t of temperatures) {
  if (t >= 15) {
    warmDays.push(t);
  }
}
console.log(warmDays); // [ 18, 21, 15 ]
```

### 10. Копія чи посилання?

Змінна з масивом зберігає не сам масив, а **посилання (reference)** на нього — «адресу полиці». Присвоєння копіює адресу, а не полицю:

```js
const original = ["a", "b"];
const sameArray = original;    // ⚠️ НЕ копія — та сама полиця
sameArray.push("c");
console.log(original);          // [ 'a', 'b', 'c' ] — оригінал теж змінився!

const realCopy = original.slice(); // ✅ нова полиця з тими ж предметами
realCopy.push("d");
console.log(original);          // [ 'a', 'b', 'c' ]
console.log(realCopy);          // [ 'a', 'b', 'c', 'd' ]

console.log([1, 2] === [1, 2]); // false — два різні масиви, хоча вміст однаковий
```

> ℹ️ Сучасніший спосіб копіювання — spread: `[...original]`. Його вивчимо в уроці 08.

### 11. Двовимірні масиви

Масив може містити інші масиви — так зручно описувати таблиці, сітки, ігрові поля:

```js
const ticTacToe = [
  ["X", "O", "X"],
  ["O", "X", " "],
  [" ", " ", "O"],
];

console.log(ticTacToe[0][2]); // X — рядок 0, стовпець 2
console.log(ticTacToe[1][1]); // X — центр

for (const row of ticTacToe) {
  console.log(row.join(" | "));
}
// X | O | X
// O | X |
//   |   | O
```

### 12. Шпаргалка: змінює чи ні?

| Змінюють оригінал (mutating) | Не змінюють (повертають нове) |
|---|---|
| `push`, `pop`, `shift`, `unshift` | `slice` |
| `splice` | `includes`, `indexOf`, `lastIndexOf`, `at` |
| `reverse`, `sort` | `join`, `concat` |
| Присвоєння `arr[i] = x` | `toSpliced`, `with`, `toReversed`, `toSorted` (ES2023) |

## 🛠 Практика в класі

### Завдання 1. Todo-список

Файл `todo.js`. Почніть з:

```js
const todos = ["Купити продукти", "Зробити ДЗ", "Подзвонити мамі"];
```

Виконайте по черзі й після кожного кроку виводьте список:

1. Додайте `"Піти в спортзал"` у кінець.
2. Додайте термінову задачу `"Оплатити інтернет"` на початок.
3. Видаліть `"Зробити ДЗ"` (знайдіть індекс через `indexOf`).
4. Замініть `"Подзвонити мамі"` на `"Подзвонити мамі о 19:00"`.
5. Виведіть нумерований список і загальну кількість задач.

**Очікуваний результат (останній крок):**

```
1. Оплатити інтернет
2. Купити продукти
3. Подзвонити мамі о 19:00
4. Піти в спортзал
Усього задач: 4
```

<details><summary>Рішення</summary>

```js
const todos = ["Купити продукти", "Зробити ДЗ", "Подзвонити мамі"];

todos.push("Піти в спортзал");
console.log(todos);

todos.unshift("Оплатити інтернет");
console.log(todos);

const homeworkIndex = todos.indexOf("Зробити ДЗ");
if (homeworkIndex !== -1) {
  todos.splice(homeworkIndex, 1);
}
console.log(todos);

const callIndex = todos.indexOf("Подзвонити мамі");
if (callIndex !== -1) {
  todos[callIndex] = "Подзвонити мамі о 19:00";
}
console.log(todos);

for (let i = 0; i < todos.length; i++) {
  console.log(`${i + 1}. ${todos[i]}`);
}
console.log(`Усього задач: ${todos.length}`);
```

</details>

### Завдання 2. Плейліст

Файл `playlist.js`:

```js
const playlist = ["Intro", "Sunrise", "Highway", "Rain", "Neon", "Outro"];
```

1. Виведіть перший, останній (`at`) і передостанній треки.
2. Отримайте «топ-3» через `slice` і переконайтеся, що оригінал не змінився.
3. Перемістіть трек `"Rain"` на початок (видаліть через `splice` і вставте через `unshift`).
4. Імітуйте відтворення: поки плейліст не порожній, беріть трек з початку (`shift`) і виводьте `▶ Зараз грає: ...`. Скільки треків прослухано?

<details><summary>Рішення</summary>

```js
const playlist = ["Intro", "Sunrise", "Highway", "Rain", "Neon", "Outro"];

console.log(playlist[0], playlist.at(-1), playlist.at(-2)); // Intro Outro Neon

const top3 = playlist.slice(0, 3);
console.log(top3);            // [ 'Intro', 'Sunrise', 'Highway' ]
console.log(playlist.length); // 6 — не змінився

const rainIndex = playlist.indexOf("Rain");
const removed = playlist.splice(rainIndex, 1); // splice повертає МАСИВ видалених: [ 'Rain' ]
playlist.unshift(removed[0]);
console.log(playlist); // [ 'Rain', 'Intro', 'Sunrise', 'Highway', 'Neon', 'Outro' ]

let played = 0;
while (playlist.length > 0) {
  const track = playlist.shift();
  console.log(`▶ Зараз грає: ${track}`);
  played++;
}
console.log(`Прослухано треків: ${played}`); // 6
```

</details>

### Завдання 3. Теги статті

Користувач ввів теги через кому з довільними пробілами і великими літерами:

```js
const rawTags = "  JavaScript, react ,TypeScript,  react, , CSS ";
```

Отримайте масив унікальних тегів у нижньому регістрі без порожніх: `[ 'javascript', 'react', 'typescript', 'css' ]`, і виведіть їх як хештеги: `#javascript #react #typescript #css`.

<details><summary>Рішення</summary>

```js
const rawTags = "  JavaScript, react ,TypeScript,  react, , CSS ";

const parts = rawTags.split(",");
const tags = [];

for (const part of parts) {
  const tag = part.trim().toLowerCase();
  if (tag === "") {
    continue; // порожні пропускаємо
  }
  if (!tags.includes(tag)) {
    tags.push(tag); // лише унікальні
  }
}

console.log(tags); // [ 'javascript', 'react', 'typescript', 'css' ]

const hashtags = [];
for (const tag of tags) {
  hashtags.push(`#${tag}`);
}
console.log(hashtags.join(" ")); // #javascript #react #typescript #css
```

</details>

## ❌ Типові помилки початківців

| Помилка | Чому | Як правильно |
|---|---|---|
| `arr[arr.length]` для останнього елемента | Індекси з 0 → такого елемента немає, `undefined` | `arr[arr.length - 1]` або `arr.at(-1)` |
| `if (arr.indexOf(x))` | Для індексу `0` умова falsy; для `-1` — truthy | `arr.includes(x)` або `indexOf(x) !== -1` |
| Плутанина `slice` і `splice` | Схожі назви, різна поведінка | `slice` — копія частини; `splice` — змінює оригінал |
| `splice(1, 3)` в очікуванні «з 1 до 3» | Другий аргумент — **кількість**, а не кінцевий індекс | Для «з 1 до 3» — `slice(1, 3)` (не змінює) або `splice(1, 2)` |
| `const copy = arr;` як «копія» | Копіюється посилання, а не масив | `arr.slice()` (або `[...arr]` — урок 08) |
| `const items = arr.push("x")` | `push` повертає довжину, а не масив | `arr.push("x");` окремо, потім використовувати `arr` |
| `[1, 2] === [1, 2]` для порівняння вмісту | Порівнюються посилання | Порівнювати поелементно в циклі |
| `for...in` для перебору масиву | Індекси-рядки, можливі зайві ключі | `for...of` або `for` |
| Видалення елементів у циклі `for` вперед через `splice` | Індекси зсуваються, елементи пропускаються | Перебирати з кінця (`i--`) або збирати новий масив |
| `if (arr)` для перевірки «є елементи» | `[]` — truthy | `if (arr.length > 0)` |

## 🏠 Домашнє завдання (~4 год)

Створіть папку `js-course/lesson-05`. Кожне завдання — окремий файл, що запускається через `node`. **Не використовуйте** `map`, `filter`, `reduce`, `forEach`, `find`, `sort` — лише цикли та методи з цього уроку. Здайте папку архівом (або так, як домовились з викладачем).

### Завдання 1 (базовий). Кошик покупок — `cart.js`

Є два масиви однакової довжини — назви та ціни:

```js
const names = ["Футболка", "Джинси", "Кросівки", "Шкарпетки"];
const prices = [450, 1200, 2800, 99];
```

1. Виведіть чек: `1. Футболка — 450 грн` тощо.
2. Порахуйте суму, найдорожчий і найдешевший товар (назву і ціну).
3. Видаліть з обох масивів товар `"Джинси"` (синхронно, через `indexOf` + `splice`) і виведіть оновлений чек.
4. Додайте `"Кепка"` за 350 грн.

### Завдання 2 (базовий). Оцінки студентів — `grades.js`

`const grades = [78, 92, 65, 88, 100, 54, 71, 95, 83, 60];`

Виведіть: кількість оцінок, середній бал (1 знак після коми), максимум, мінімум, новий масив оцінок ≥ 80 (через цикл і `push`), кількість оцінок нижче 60, чи є хоча б одна `100` (`includes`), позицію першої оцінки `88`.

### Завдання 3 (середній). Робота з текстом — `text.js`

Дано `const text = "Масиви в JavaScript — це просто. Масиви є всюди: у кошику, у списку задач, у плейлісті."`

1. Порахуйте кількість слів (через `split`).
2. Знайдіть найдовше слово (очистіть від розділових знаків `.,:—` за допомогою `replaceAll` перед `split`).
3. Виведіть усі унікальні слова в нижньому регістрі.
4. Зробіть «Title Case»: кожне слово з великої літери, зберіть назад через `join(" ")`.

### Завдання 4 (середній). Історія дій з Undo — `undo.js`

Реалізуйте простий редактор тексту зі **стеком** історії:

- `let text = ""`, `const history = []`;
- «дія» — перед зміною тексту зберігаємо поточний стан у `history` (`push`), потім змінюємо;
- «undo» — відновлюємо текст з `history.pop()`, якщо історія не порожня, інакше виводимо `Нічого скасовувати`.

Виконайте вручну послідовність: додати `"Привіт"`, додати `", світ"`, додати `"!"`, undo, undo, додати `" JS"`, undo, undo, undo. Виводьте текст після кожного кроку.

### Завдання 5 (⭐ просунутий). Морський бій (поле) — `battleship.js`

1. Створіть двовимірний масив 5×5, заповнений `"~"` (вкладеними циклами з `push`).
2. Розставте 3 кораблі по 1 клітинці (`"S"`) за координатами з масиву `const ships = [[0, 1], [2, 3], [4, 4]]`.
3. Дано масив пострілів `const shots = [[0, 0], [0, 1], [3, 3], [2, 3], [4, 4]]`. Для кожного: якщо влучили — `"X"` і `Влучання!`, інакше — `"o"` і `Мимо`.
4. Виведіть поле (з нумерацією рядків і стовпців) і кількість кораблів, що залишились. Кораблі на виведеному полі мають бути приховані (виводьте `"~"` замість `"S"`).

**Критерії оцінювання (100 балів):**

- [ ] Усі файли запускаються без помилок; не використано заборонені методи — **10 балів**
- [ ] Завдання 1: чек, сума/мін/макс, синхронне видалення і додавання — **20 балів**
- [ ] Завдання 2: усі 8 показників правильні — **15 балів**
- [ ] Завдання 3: `split`/`join`, очищення, унікальні слова, Title Case — **20 балів**
- [ ] Завдання 4: коректна робота стеку (`push`/`pop`), обробка порожньої історії — **15 балів**
- [ ] ⭐ Завдання 5: двовимірний масив, логіка пострілів, приховування кораблів — **10 балів**
- [ ] Якість коду: правильний вибір `slice`/`splice`, `includes`/`indexOf`, зрозумілі імена — **10 балів**

## ❓ Питання для самоперевірки

1. З якого індексу починається масив? Як отримати останній елемент двома способами?
2. Чому можна викликати `push` на масиві, оголошеному через `const`?
3. Що повертають `push` і `pop`?
4. Яка різниця між `slice` і `splice`?
5. Коли використовувати `includes`, а коли `indexOf`?
6. Що поверне `"a-b-c".split("-")` і `["a", "b", "c"].join("-")`?
7. Що виведе код: `const a = [1, 2]; const b = a; b.push(3); console.log(a);`? Чому?
8. Як зробити копію масиву методами з цього уроку?
9. Чим відрізняються черга і стек? Які методи для кожного?
10. Як звернутися до елемента в другому рядку, третьому стовпці двовимірного масиву `grid`?

<details><summary>Відповіді (для викладача)</summary>

1. З `0`. `arr[arr.length - 1]` або `arr.at(-1)`.
2. `const` забороняє перепризначення змінної, але не зміну вмісту масиву, на який вона посилається.
3. `push` — нову довжину масиву; `pop` — видалений останній елемент (або `undefined` для порожнього).
4. `slice(start, end)` повертає копію частини і не змінює оригінал; `splice(start, deleteCount, ...items)` змінює оригінал (видаляє/вставляє/замінює) і повертає масив видалених елементів.
5. `includes` — коли потрібна лише відповідь так/ні; `indexOf` — коли потрібна позиція (наприклад, щоб видалити через `splice`).
6. `["a", "b", "c"]` і `"a-b-c"`.
7. `[1, 2, 3]` — `b` і `a` посилаються на той самий масив.
8. `arr.slice()`.
9. Стек — «останнім прийшов, першим вийшов» (`push` + `pop`); черга — «першим прийшов, першим вийшов» (`push` + `shift`).
10. `grid[1][2]`.

</details>

## 📚 Корисні ресурси

- [javascript.info: Масиви (укр.)](https://uk.javascript.info/array)
- [MDN: Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)
- [MDN: Array.prototype.splice()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/splice)
- [MDN: Array.prototype.slice()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)
- [MDN: String.prototype.split()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/split)
- [MDN: Array.prototype.with()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/with)

**Наступний урок:** [06-functions-basics.md](06-functions-basics.md) — Функції: основи
