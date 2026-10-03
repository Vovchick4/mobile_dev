# Урок 14. Context: this, call/apply/bind

> **Модуль 1. Фундамент JavaScript та Git** · Аудиторно: 2 год · Самостійно: 4 год

## 🎯 Мета уроку

Розібратися, що таке `this` у JavaScript, від чого залежить його значення, чому контекст «губиться» в callback-ах і як керувати ним за допомогою arrow functions та методів `call`, `apply`, `bind`.

**Після уроку студент зможе:**

- визначити значення `this` у методі об'єкта, у звичайній функції, у strict mode та в arrow function;
- пояснити, чому `this` «губиться», коли метод передається як callback, і виправити це;
- обрати між arrow function і звичайною функцією залежно від того, чи потрібен власний `this`;
- викликати функцію з явним контекстом через `call`, `apply` та створити прив'язану функцію через `bind`;
- написати простий клас з `constructor` і методами, що використовують `this`.

## 📋 Передумови

- Урок 06: функції, arrow functions.
- Урок 08: об'єкти, методи об'єктів, spread/rest.
- Урок 13: scope, lexical scope, closures.

## ⏱ План заняття (для викладача)

| Час | Етап | Що робимо |
|---|---|---|
| 0:00–0:10 | Розминка | Згадуємо методи об'єкта з уроку 08: як методу дістати інші властивості того ж об'єкта? |
| 0:10–0:30 | Теорія | `this` у методах, «правило крапки», `this` у звичайній функції, global, strict mode |
| 0:30–0:45 | Теорія | Втрата контексту в callback-ах (`setTimeout`, передача методу як аргументу) |
| 0:45–1:00 | Теорія | Arrow vs regular functions: лексичний `this` |
| 1:00–1:15 | Теорія | `call`, `apply`, `bind`; короткий вступ до класів |
| 1:15–1:50 | Практика | Завдання 1–3 |
| 1:50–2:00 | Підсумок | Шпаргалка «як визначити this», пояснення домашнього завдання |

## 📖 Теорія

### Навіщо потрібен `this`

Згадаємо об'єкт користувача з методом:

```js
const user = {
  name: 'Олена',
  greet() {
    console.log(`Привіт, я ${user.name}`);
  },
};

user.greet(); // Привіт, я Олена
```

Працює, але метод «прибитий» до змінної `user`. Якщо скопіювати метод в інший об'єкт або перейменувати змінну — все зламається. Потрібен спосіб сказати «**той об'єкт, у якого мене зараз викликали**». Саме це і є `this`.

```js
const user = {
  name: 'Олена',
  greet() {
    console.log(`Привіт, я ${this.name}`);
  },
};

user.greet(); // Привіт, я Олена
```

**Аналогія:** слово «я». Коли Олена каже «я втомилася», «я» — це Олена. Коли те саме речення каже Петро, «я» — це Петро. Значення слова залежить від того, **хто говорить** у момент мовлення. Так само `this` залежить від того, **як функцію викликали**, а не де її написали.

> ⚠️ Це головна відмінність від scope з уроку 13. Scope — **лексичний** (важливо, де написано). `this` у звичайних функціях — **динамічний** (важливо, як викликано).

### Правило крапки: `this` у методі

Коли функцію викликають як `object.method()`, `this` всередині дорівнює тому, що стоїть **перед крапкою**.

```js
function showPrice() {
  console.log(`${this.title}: ${this.price} грн`);
}

const phone = { title: 'Телефон', price: 12000, showPrice };
const laptop = { title: 'Ноутбук', price: 35000, showPrice };

phone.showPrice();  // Телефон: 12000 грн   (this === phone)
laptop.showPrice(); // Ноутбук: 35000 грн   (this === laptop)
```

Одна функція — два різні `this`, бо викликали з різних об'єктів.

`this` дає змогу методам змінювати стан свого об'єкта:

```js
const cart = {
  items: [],
  total: 0,
  add(product) {
    this.items.push(product);
    this.total += product.price;
    return this; // повертаємо об'єкт, щоб можна було робити ланцюжок
  },
  print() {
    console.log(`Товарів: ${this.items.length}, сума: ${this.total} грн`);
  },
};

cart.add({ title: 'Кава', price: 90 }).add({ title: 'Круасан', price: 65 });
cart.print(); // Товарів: 2, сума: 155 грн
```

### `this` у звичайній функції, global та strict mode

Якщо функцію викликати **без крапки**, просто `fn()`, то:

| Режим | `this` у `fn()` |
|---|---|
| Non-strict (звичайний скрипт) | глобальний об'єкт (`window` у браузері, `globalThis`) |
| **Strict mode** (`'use strict'`, модулі `type="module"`, класи) | `undefined` |

```js
function whoAmI() {
  console.log(this);
}
whoAmI(); // у браузері (звичайний <script>): Window {...}
```

```js
'use strict';

function whoAmI() {
  console.log(this);
}
whoAmI(); // undefined
```

**Strict mode** — «суворий режим» JavaScript, що забороняє небезпечні старі можливості. Він вмикається рядком `'use strict';` на початку файлу або функції, а також **автоматично** в ES-модулях (`<script type="module">`, Vite-проєкти) і в тілі класів. Тобто в сучасному коді ви майже завжди в strict mode.

> 💡 `undefined` краще за `window`: якщо `this` випадково «загубився», ви одразу отримаєте помилку `Cannot read properties of undefined`, а не тихо змінене глобальне значення.

На верхньому рівні звичайного скрипта в браузері `this === window`, а в ES-модулі `this === undefined`. Покладатися на це не варто — для глобального об'єкта є універсальне ім'я `globalThis`.

### Втрата контексту

Найчастіша проблема з `this`: метод **відірвали від об'єкта** — і крапки при виклику вже немає.

```js
'use strict';

const timer = {
  seconds: 10,
  showTime() {
    console.log(`Залишилось: ${this.seconds} с`);
  },
};

timer.showTime(); // Залишилось: 10 с ✅

const show = timer.showTime; // скопіювали ПОСИЛАННЯ на функцію
show(); // TypeError: Cannot read properties of undefined (reading 'seconds') ❌
```

Функція та сама, але викликали її без крапки → `this === undefined`.

Те саме відбувається, коли ми **передаємо метод як callback**:

```js
const timer = {
  seconds: 10,
  showTime() {
    console.log(`Залишилось: ${this.seconds} с`);
  },
};

setTimeout(timer.showTime, 1000);
// Залишилось: undefined с  (у браузері this === window, у window немає seconds)
```

`setTimeout` отримує саму функцію і пізніше викликає її як звичайну `fn()` — про `timer` вона нічого не знає.

Ще один типовий випадок — звичайна функція всередині методу:

```js
const team = {
  name: 'Frontend',
  members: ['Іра', 'Макс'],
  print() {
    this.members.forEach(function (member) {
      console.log(`${member} з команди ${this.name}`);
      // TypeError у strict mode: this === undefined всередині function
    });
  },
};
```

Внутрішня `function` має **власний** `this`, а `forEach` викликає її без крапки.

### Arrow functions: `this` береться ззовні

**Arrow functions не мають власного `this`.** Вони беруть `this` з оточення, у якому їх **написано** (як звичайну змінну через scope chain). Тобто для arrow function `this` — лексичний.

Виправляємо приклад з `forEach`:

```js
const team = {
  name: 'Frontend',
  members: ['Іра', 'Макс'],
  print() {
    this.members.forEach((member) => {
      console.log(`${member} з команди ${this.name}`); // this — від print()
    });
  },
};

team.print();
// Іра з команди Frontend
// Макс з команди Frontend
```

І приклад з `setTimeout`:

```js
const timer = {
  seconds: 10,
  start() {
    setTimeout(() => {
      console.log(`Старт! Залишилось: ${this.seconds} с`);
    }, 1000);
  },
};

timer.start(); // через 1 с: Старт! Залишилось: 10 с
```

> ⚠️ **Не робіть методи об'єкта стрілковими**, якщо в них потрібен `this`:

```js
const product = {
  title: 'Чашка',
  show: () => {
    console.log(this.title); // this взято ззовні об'єкта (global/модуль), а не product
  },
};

product.show(); // undefined (або помилка в модулі)
```

Фігурні дужки об'єкта `{}` — **не** scope, тож стрілка «бачить» `this` того коду, де написано весь об'єкт.

| | Звичайна функція (`function`, метод `method() {}`) | Arrow function `() => {}` |
|---|---|---|
| Власний `this` | Так, залежить від способу виклику | Ні, бере з місця, де написана |
| Можна змінити `this` через `call/apply/bind` | Так | Ні (ігнорується) |
| Підходить для методів об'єкта | ✅ Так | ❌ Ні |
| Підходить для callback всередині методу | ⚠️ Втрачає `this` | ✅ Так |
| Можна викликати з `new` | Так (function) | Ні |

### `call`, `apply`, `bind`: явно задаємо `this`

Кожна звичайна функція має три методи для керування контекстом.

**`call(thisArg, arg1, arg2, ...)`** — викликає функцію **одразу** з указаним `this` і аргументами через кому.

```js
function introduce(greeting, punctuation) {
  console.log(`${greeting}, я ${this.name}${punctuation}`);
}

const anna = { name: 'Анна' };
const ivan = { name: 'Іван' };

introduce.call(anna, 'Привіт', '!'); // Привіт, я Анна!
introduce.call(ivan, 'Добрий день', '.'); // Добрий день, я Іван.
```

**`apply(thisArg, [args])`** — те саме, але аргументи передаються **масивом**.

```js
introduce.apply(anna, ['Хай', '!!!']); // Хай, я Анна!!!
```

> 💡 Запам'ятайте: **A**pply — **A**rray, **C**all — **C**omma (через кому). Сьогодні замість `apply` часто пишуть `call` зі spread: `introduce.call(anna, ...args)`.

**`bind(thisArg, ...args)`** — **не викликає** функцію, а повертає **нову** функцію, у якої `this` назавжди прив'язаний.

```js
const timer = {
  seconds: 10,
  showTime() {
    console.log(`Залишилось: ${this.seconds} с`);
  },
};

const boundShow = timer.showTime.bind(timer);
boundShow(); // Залишилось: 10 с

setTimeout(timer.showTime.bind(timer), 1000); // через 1 с: Залишилось: 10 с
```

`bind` також може «зафіксувати» перші аргументи (partial application):

```js
function calcPrice(taxRate, price) {
  return Math.round(price * (1 + taxRate));
}

const withVAT = calcPrice.bind(null, 0.2); // this не потрібен → null
console.log(withVAT(100)); // 120
console.log(withVAT(250)); // 300
```

Прив'язку `bind` змінити вже не можна:

```js
const bound = introduce.bind(anna);
bound.call(ivan, 'Привіт', '!'); // Привіт, я Анна!  ← bind «переміг»
```

| Метод | Викликає одразу? | Аргументи | Повертає |
|---|---|---|---|
| `call` | Так | через кому | результат функції |
| `apply` | Так | масивом | результат функції |
| `bind` | Ні | через кому (частково) | нову функцію |

Практичний приклад — «позичаємо» метод у іншого об'єкта:

```js
const admin = {
  name: 'Admin',
  getBadge() {
    return `[${this.name.toUpperCase()}]`;
  },
};

const guest = { name: 'guest' };
console.log(admin.getBadge.call(guest)); // [GUEST]
```

### Короткий вступ до класів

Коли потрібно багато однакових об'єктів (користувачі, товари, задачі), їх зручно створювати за «кресленням» — **класом**. Детальніше класи будуть у TypeScript (Модуль 2); тут — лише щоб побачити `this` у дії.

```js
class Todo {
  constructor(title) {
    // this — новий об'єкт, який зараз створюється
    this.title = title;
    this.done = false;
  }

  toggle() {
    this.done = !this.done;
  }

  toString() {
    return `${this.done ? '✅' : '⬜'} ${this.title}`;
  }
}

const todo1 = new Todo('Вивчити this');
const todo2 = new Todo('Зробити домашку');

todo1.toggle();
console.log(todo1.toString()); // ✅ Вивчити this
console.log(todo2.toString()); // ⬜ Зробити домашку
```

- `class Todo` — опис «креслення».
- `constructor` — функція, що запускається при `new Todo(...)`; `this` у ній — новий об'єкт.
- `toggle`, `toString` — методи, спільні для всіх екземплярів; `this` — той екземпляр, на якому викликали.
- Тіло класу завжди в strict mode.

Втрата контексту в класах така сама, як і в об'єктах:

```js
const toggle = todo2.toggle;
// toggle(); // TypeError: Cannot read properties of undefined (reading 'done')
```

Рішення — **поле класу зі стрілковою функцією**. Стрілка створюється для кожного екземпляра і бере `this` з конструктора:

```js
class Counter {
  count = 0; // поле класу

  increment = () => {
    this.count += 1;
    console.log(this.count);
  };
}

const counter = new Counter();
const inc = counter.increment;
inc(); // 1
setTimeout(counter.increment, 500); // 2
```

> 💡 Саме так (стрілкою або через `bind`) раніше писали обробники подій у класових React-компонентах. У сучасному React ми використовуємо функціональні компоненти, де `this` немає взагалі, — але на співбесідах про `this` питають обов'язково.

### Шпаргалка: як визначити `this`

Перевіряйте за порядком:

1. Функція — **arrow**? → `this` береться з місця, де написана. Кінець.
2. Викликано з **`new`**? → `this` — новий об'єкт.
3. Викликано через **`call/apply`** або функція створена через **`bind`**? → `this` — переданий об'єкт.
4. Викликано як **`obj.method()`**? → `this === obj`.
5. Просто **`fn()`**? → `undefined` у strict mode, `globalThis` у звичайному.

## 🛠 Практика в класі

### Завдання 1. Передбачте `this`

Не запускаючи, визначте, що виведе кожен рядок. Код у strict mode (запускайте як `node file.mjs` або в `<script type="module">`).

```js
const shop = {
  name: 'TechStore',
  getName() {
    return this?.name;
  },
  getNameArrow: () => typeof this,
  delayed() {
    return [1].map(function () {
      return this?.name;
    })[0];
  },
  delayedArrow() {
    return [1].map(() => this.name)[0];
  },
};

console.log(shop.getName());       // 1
const fn = shop.getName;
console.log(fn());                 // 2
console.log(shop.getNameArrow());  // 3
console.log(shop.delayed());       // 4
console.log(shop.delayedArrow());  // 5
console.log(fn.call({ name: 'Rozetka' })); // 6
```

`this?.name` — optional chaining: якщо `this` дорівнює `undefined`, отримаємо `undefined` замість помилки.

<details><summary>Рішення</summary>

```
1: 'TechStore'  — виклик через крапку, this === shop
2: undefined    — виклик без крапки, strict mode → this === undefined
3: 'undefined'  — arrow бере this з верхнього рівня модуля, де this === undefined
4: undefined    — звичайна function всередині map має власний this (undefined)
5: 'TechStore'  — arrow бере this з delayedArrow, а той викликано як shop.delayedArrow()
6: 'Rozetka'    — call явно задав this
```

</details>

### Завдання 2. Виправте таймер зворотного відліку

Код має виводити `3, 2, 1, Старт!` раз на секунду, але падає з помилкою. Виправте **двома** способами: через arrow function і через `bind`.

```js
const countdown = {
  value: 3,
  start() {
    const intervalId = setInterval(function () {
      if (this.value === 0) {
        console.log('Старт!');
        clearInterval(intervalId);
        return;
      }
      console.log(this.value);
      this.value -= 1;
    }, 1000);
  },
};

countdown.start();
```

`setInterval(fn, ms)` викликає `fn` кожні `ms` мілісекунд, `clearInterval(id)` — зупиняє.

<details><summary>Рішення</summary>

```js
// Спосіб 1: arrow function бере this з start()
const countdown = {
  value: 3,
  start() {
    const intervalId = setInterval(() => {
      if (this.value === 0) {
        console.log('Старт!');
        clearInterval(intervalId);
        return;
      }
      console.log(this.value);
      this.value -= 1;
    }, 1000);
  },
};

countdown.start();
// 3
// 2
// 1
// Старт!
```

```js
// Спосіб 2: bind прив'язує this до countdown
const countdown = {
  value: 3,
  start() {
    const intervalId = setInterval(
      function () {
        if (this.value === 0) {
          console.log('Старт!');
          clearInterval(intervalId);
          return;
        }
        console.log(this.value);
        this.value -= 1;
      }.bind(this),
      1000,
    );
  },
};

countdown.start();
```

</details>

### Завдання 3. Клас `ShoppingCart`

Напишіть клас `ShoppingCart`:

- `constructor(owner)` — зберігає ім'я власника, створює порожній масив `items`;
- `add(title, price, qty = 1)` — додає товар, повертає `this` (для ланцюжка);
- `getTotal()` — повертає суму з урахуванням кількості;
- `printReceipt()` — виводить кожен товар і загальну суму.

Потім передайте `cart.printReceipt` у `setTimeout` так, щоб він спрацював правильно.

```js
const cart = new ShoppingCart('Оля');
cart.add('Футболка', 450, 2).add('Кепка', 300);
console.log(cart.getTotal()); // 1200
setTimeout(/* ваш код */, 500);
// Чек для: Оля
// Футболка x2 — 900 грн
// Кепка x1 — 300 грн
// Разом: 1200 грн
```

<details><summary>Рішення</summary>

```js
class ShoppingCart {
  constructor(owner) {
    this.owner = owner;
    this.items = [];
  }

  add(title, price, qty = 1) {
    this.items.push({ title, price, qty });
    return this;
  }

  getTotal() {
    return this.items.reduce((sum, item) => sum + item.price * item.qty, 0);
  }

  printReceipt() {
    console.log(`Чек для: ${this.owner}`);
    this.items.forEach((item) => {
      console.log(`${item.title} x${item.qty} — ${item.price * item.qty} грн`);
    });
    console.log(`Разом: ${this.getTotal()} грн`);
  }
}

const cart = new ShoppingCart('Оля');
cart.add('Футболка', 450, 2).add('Кепка', 300);
console.log(cart.getTotal()); // 1200

setTimeout(cart.printReceipt.bind(cart), 500);
// або: setTimeout(() => cart.printReceipt(), 500);
```

</details>

## ❌ Типові помилки початківців

| Помилка | Чому | Як правильно |
|---|---|---|
| Метод об'єкта написано стрілкою `show: () => this.x` | Arrow не має свого `this`, бере зовнішній | Скорочений синтаксис методу `show() { ... }` |
| Передача методу як callback `setTimeout(obj.method, 100)` | Метод викликається без крапки → `this` втрачено | `obj.method.bind(obj)` або `() => obj.method()` |
| `function` всередині методу (`forEach(function...)`) | Внутрішня функція має власний `this` | Arrow function у callback-ах |
| Думати, що `this` визначається там, де функцію написано | Для звичайних функцій важливий спосіб виклику | Користуватися шпаргалкою з 5 кроків |
| Плутати `call` і `bind` | `call` викликає одразу, `bind` повертає нову функцію | `bind` — коли функцію викличе хтось інший пізніше |
| Писати `fn.bind(obj)()` всюди замість `fn.call(obj)` | Зайва функція, гірша читабельність | Для одноразового виклику — `call` |
| Очікувати, що `call/bind` змінить `this` у arrow function | Arrow ігнорує явний `this` | Використовувати звичайну функцію, якщо `this` має змінюватися |
| Забути `new` перед класом | `TypeError: Class constructor cannot be invoked without 'new'` | `const t = new Todo('...')` |

## 🏠 Домашнє завдання (~4 год)

Репозиторій `js-this-context`. Кожне завдання — окрема гілка і PR з описом за шаблоном; принаймні один PR має пройти рев'ю одногрупника (у парах, як на уроці 12). Здати посилання на репозиторій.

### Завдання 1 (базовий). Пояснення `this` — ~45 хв

Створіть файл `task1.js` з 6 власними фрагментами коду — по одному на кожен випадок: метод об'єкта, функція без крапки у strict mode, arrow у методі, arrow як метод, `call`, `bind`. Для кожного в коментарі вкажіть результат і пояснення через шпаргалку з уроку.

### Завдання 2 (базовий). Профіль користувача — ~45 хв

Створіть об'єкт `profile` з полями `firstName`, `lastName`, `skills` (масив) і методами:

- `getFullName()` — повертає повне ім'я;
- `addSkill(skill)` — додає навичку, якщо її ще немає, повертає `this`;
- `printSkills()` — через `forEach` виводить `Олена знає: JavaScript` для кожної навички (без втрати `this`!).

Покажіть ланцюжок `profile.addSkill('Git').addSkill('JS').printSkills()`.

### Завдання 3 (середній). `call`, `apply`, `bind` на практиці — ~1 год

1. Напишіть функцію `formatOrder(currency, discount)`, яка використовує `this.title` і `this.price` і повертає рядок `"Навушники: 1080 грн (знижка 10%)"`. Викличте її для двох різних об'єктів-товарів через `call` і через `apply`.
2. За допомогою `bind` створіть `formatInUAH` з зафіксованою валютою `'грн'`, прив'язану до одного товару.
3. Знайдіть максимальну ціну в масиві чисел через `Math.max.apply(null, prices)` і через spread. Поясніть у коментарі, що робить `apply` у цьому випадку.

### Завдання 4 (середній). Клас `Timer` — ~1 год

Клас `Timer` з полем `seconds` і методами `start()`, `pause()`, `reset()`. `start()` використовує `setInterval` і щосекунди виводить залишок; при `0` виводить «Час вийшов!» і зупиняється. Повторний `start()` під час роботи не повинен запускати другий інтервал. Продемонструйте, що `setTimeout(timer.pause, 2500)` ламає контекст, і виправте це (через `bind` або поле-стрілку).

### Завдання 5 (⭐ просунутий). Власний `myBind` — ~30 хв

Реалізуйте функцію `myBind(fn, context, ...presetArgs)`, яка поводиться як `fn.bind(context, ...presetArgs)`, не використовуючи `bind` (підказка: closure + `call`). Перевірте на прикладах з уроку.

### Критерії оцінювання

| Критерій | Бали |
|---|:---:|
| Завдання 1: 6 фрагментів, правильні пояснення | 15 |
| Завдання 2: методи працюють, `this` не втрачається, ланцюжок | 15 |
| Завдання 3: правильне використання `call`, `apply`, `bind` | 20 |
| Завдання 4: клас `Timer` працює, без подвійних інтервалів, втрату контексту продемонстровано й виправлено | 20 |
| ⭐ Завдання 5: `myBind` працює з контекстом і частковими аргументами | 10 |
| Чистий код: `const/let`, зрозумілі імена, коментарі | 10 |
| Гілки + PR з описом, щонайменше один PR пройшов рев'ю | 10 |
| **Разом** | **100** |

## ❓ Питання для самоперевірки

1. Від чого залежить значення `this` у звичайній функції?
2. Що буде `this` у функції, викликаній як `fn()`, у strict mode і без нього?
3. Чому `setTimeout(user.sayHi, 1000)` втрачає контекст?
4. Звідки arrow function бере `this`?
5. Чому не варто робити методи об'єкта стрілковими?
6. Чим відрізняються `call`, `apply` і `bind`?
7. Чи можна змінити `this` у функції, яку вже прив'язали через `bind`?
8. Що таке `this` у `constructor` класу?
9. Назвіть два способи передати метод класу в `setTimeout` без втрати контексту.

<details><summary>Відповіді (для викладача)</summary>

1. Від способу виклику: через крапку, через `new`, через `call/apply/bind` чи просто `fn()`.
2. Strict mode — `undefined`; звичайний режим — глобальний об'єкт (`window` / `globalThis`).
3. `setTimeout` отримує лише посилання на функцію і пізніше викликає її як `fn()`, без об'єкта перед крапкою.
4. Arrow не має власного `this` — бере `this` із лексичного оточення, де її створено (як звичайну змінну із зовнішнього scope).
5. Фігурні дужки об'єкта не створюють scope, тож стрілка візьме `this` зовнішнього коду (global/модуля), а не об'єкта.
6. `call` і `apply` викликають функцію одразу (аргументи через кому / масивом), `bind` повертає нову функцію з прив'язаним `this` (і, за потреби, першими аргументами).
7. Ні. Повторні `bind`, `call`, `apply` не змінять `this` прив'язаної функції.
8. Новий об'єкт-екземпляр, що створюється викликом `new`.
9. `setTimeout(obj.method.bind(obj), ms)`, `setTimeout(() => obj.method(), ms)` або оголосити метод як поле-стрілку в класі.

</details>

## 📚 Корисні ресурси

- [javascript.info (uk): Методи об'єктів, "this"](https://uk.javascript.info/object-methods)
- [javascript.info (uk): Прив'язка контексту до функції](https://uk.javascript.info/bind)
- [javascript.info (uk): Повторення стрілочних функцій](https://uk.javascript.info/arrow-functions)
- [javascript.info (uk): Декоратори та переадресація виклику, call/apply](https://uk.javascript.info/call-apply-decorators)
- [javascript.info (uk): Синтаксис класу](https://uk.javascript.info/class)
- [MDN: this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)
- [MDN: Function.prototype.bind()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/bind)
- [MDN: Strict mode](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Strict_mode)

**Наступний урок:** [15-event-loop-promises.md](15-event-loop-promises.md) — Асинхронність: Event Loop, callbacks, Promises
