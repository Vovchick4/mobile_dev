# Урок 15. Асинхронність: Event Loop, callbacks, Promises

> **Модуль 1. Фундамент JavaScript та Git** · Аудиторно: 2 год · Самостійно: 4 год

## 🎯 Мета уроку

Зрозуміти, як JavaScript, маючи лише один потік, виконує довгі операції (таймери, запити до сервера) без «зависання» сторінки, і навчитися працювати з асинхронним кодом через callbacks та Promises.

**Після уроку студент зможе:**

- пояснити різницю між синхронним і асинхронним кодом;
- описати роботу call stack, Web APIs, task queue та microtask queue і передбачити порядок виводу коду з `setTimeout` і `Promise`;
- написати асинхронну функцію з callback і пояснити проблему callback hell;
- створити Promise через `new Promise` і обробити результат за допомогою `then`, `catch`, `finally`;
- будувати ланцюжки промісів і обирати між `Promise.all`, `allSettled`, `race`, `any`.

## 📋 Передумови

- Урок 06–07: функції, callbacks у методах масивів.
- Урок 13: closures, `setTimeout` у класичному багу з циклом.
- Урок 14: arrow functions.

## ⏱ План заняття (для викладача)

| Час | Етап | Що робимо |
|---|---|---|
| 0:00–0:10 | Розминка | Аналогія з кав'ярнею: бариста не стоїть біля кавоварки, а приймає наступне замовлення |
| 0:10–0:25 | Теорія | Sync vs async, call stack, `setTimeout` |
| 0:25–0:45 | Теорія + демо | Event Loop: Web APIs, task queue, microtask queue; візуалізація на loupe |
| 0:45–0:55 | Теорія | Callbacks, error-first, callback hell |
| 0:55–1:20 | Теорія | Promise: стани, створення, `then/catch/finally`, ланцюжки, комбінатори |
| 1:20–1:55 | Практика | Завдання 1–3 |
| 1:55–2:00 | Підсумок | Питання, пояснення домашнього завдання |

## 📖 Теорія

### Синхронний і асинхронний код

**Синхронний код** виконується рядок за рядком: наступний рядок чекає, поки завершиться попередній.

```js
console.log('1. Відкриваємо застосунок');
console.log('2. Показуємо меню');
console.log('3. Готово');
// 1. Відкриваємо застосунок
// 2. Показуємо меню
// 3. Готово
```

Але що, якщо одна операція триває довго — наприклад, запит погоди на сервер (1–3 секунди)? Якби JS чекав синхронно, сторінка б «замерзла»: кнопки не натискаються, скрол не працює.

**Асинхронний код** — це «запусти довгу операцію, а коли буде результат — виклич мою функцію». Поки чекаємо, програма робить інше.

**Аналогія — кав'ярня.** Бариста (JavaScript) один. Синхронно: прийняв замовлення, поставив каву і 3 хвилини дивиться на кавоварку, а черга стоїть. Асинхронно: поставив каву в кавоварку (вона працює сама), приймає наступне замовлення, а коли кавоварка пікне — віддає каву.

```js
console.log('1. Запит погоди надіслано');

setTimeout(() => {
  console.log('3. Погода отримана: +18°C');
}, 2000);

console.log('2. Показуємо скелетон завантаження');
// 1. Запит погоди надіслано
// 2. Показуємо скелетон завантаження
// (через 2 с) 3. Погода отримана: +18°C
```

`setTimeout(callback, ms)` — «виклич `callback` **не раніше** ніж через `ms` мілісекунд». Повертає id, яким таймер можна скасувати через `clearTimeout(id)`.

### Call stack — стек викликів

JavaScript **однопотоковий**: у кожен момент виконується лише одна річ. Що саме — визначає **call stack** (стек викликів), стопка «тарілок»: нову функцію кладуть зверху, а знімають теж зверху.

```js
function getTemp() {
  return 18;
}

function formatWeather() {
  const temp = getTemp();
  return `${temp}°C`;
}

function render() {
  console.log(formatWeather());
}

render(); // 18°C
```

Стан стеку в момент виконання `getTemp`:

```
┌───────────────┐
│ getTemp       │ ← виконується зараз
│ formatWeather │
│ render        │
│ (global)      │
└───────────────┘
```

Коли функція повертає результат, її знімають зі стеку. Якщо стек нескінченно росте (рекурсія без виходу) — отримаємо `RangeError: Maximum call stack size exceeded`.

> ⚠️ Поки стек зайнятий, браузер нічого не може зробити: не перемальовує сторінку, не обробляє кліки. Довгий синхронний цикл «вішає» вкладку.

### Web APIs, черги та Event Loop

Таймери, мережеві запити, події кліку — це **не частина мови JavaScript**. Їх надає середовище (браузер або Node.js) — **Web APIs**. Вони працюють паралельно зі стеком.

Повна схема:

```
   ┌──────────────┐        ┌───────────────────────┐
   │  Call Stack  │ ─────► │ Web APIs (браузер)     │
   │              │        │ setTimeout, fetch,     │
   └──────▲───────┘        │ click events...        │
          │                └──────────┬────────────┘
          │                           │ коли готово —
          │                           ▼ callback у чергу
          │        ┌───────────────────────────────────┐
          │        │ Microtask queue: then/catch/finally│ ← пріоритет!
          │        ├───────────────────────────────────┤
          └────────│ Task queue: setTimeout, події      │
     Event Loop    └───────────────────────────────────┘
```

**Event Loop** — «диспетчер», що постійно повторює:

1. Виконати все, що в **call stack**, доки він не спорожніє.
2. Виконати **всі** мікрозадачі з **microtask queue** (обробники промісів).
3. Взяти **одну** задачу з **task queue** (callback `setTimeout`, обробник кліку), покласти в стек → повернутися до кроку 1.
4. Між задачами браузер може перемалювати сторінку.

| Черга | Що туди потрапляє | Пріоритет |
|---|---|---|
| Microtask queue | callbacks `then/catch/finally`, `await`, `queueMicrotask` | Вища — виконуються всі, щойно стек порожній |
| Task (macrotask) queue | `setTimeout`, `setInterval`, події DOM | Нижча — по одній за раз |

Класичний приклад зі співбесіди:

```js
console.log('1');

setTimeout(() => console.log('2'), 0);

Promise.resolve().then(() => console.log('3'));

console.log('4');

// 1
// 4
// 3
// 2
```

Розбір:

1. `console.log('1')` — синхронно → **1**.
2. `setTimeout(..., 0)` — передано Web API; майже одразу callback іде в **task queue**.
3. `Promise.resolve().then(...)` — callback іде в **microtask queue**.
4. `console.log('4')` — синхронно → **4**.
5. Стек порожній → спочатку **всі мікрозадачі** → **3**.
6. Потім задача з task queue → **2**.

> 💡 `setTimeout(fn, 0)` не означає «миттєво». Це «якнайшвидше, але **після** поточного синхронного коду і всіх мікрозадач».

### Callbacks

**Callback** — функція, яку передають іншій функції, щоб та викликала її пізніше. Ви вже бачили callbacks у `map` і `forEach` (синхронні). В асинхронному коді callback — це «що зробити, коли результат буде готовий».

Імітуємо запит до сервера:

```js
function getUser(id, callback) {
  console.log(`Завантажуємо користувача ${id}...`);
  setTimeout(() => {
    const user = { id, name: 'Олена' };
    callback(user);
  }, 1000);
}

getUser(1, (user) => {
  console.log(`Привіт, ${user.name}!`);
});
// Завантажуємо користувача 1...
// (через 1 с) Привіт, Олена!
```

Чому не можна просто повернути результат через `return`?

```js
function getUserWrong(id) {
  setTimeout(() => {
    return { id, name: 'Олена' }; // return з callback-а таймера, а не з getUserWrong
  }, 1000);
}

console.log(getUserWrong(1)); // undefined
```

Помилки в callback-стилі традиційно передають **першим аргументом** (error-first callback, стиль Node.js):

```js
function getUser(id, callback) {
  setTimeout(() => {
    if (id <= 0) {
      callback(new Error('Некоректний id'), null);
      return;
    }
    callback(null, { id, name: 'Олена' });
  }, 500);
}

getUser(-1, (error, user) => {
  if (error) {
    console.log('Помилка:', error.message);
    return;
  }
  console.log(user.name);
});
// Помилка: Некоректний id
```

### Callback hell

Проблема з'являється, коли кожна наступна операція залежить від попередньої: отримати користувача → його замовлення → деталі першого замовлення → доставку.

```js
getUser(1, (error, user) => {
  if (error) return console.log(error.message);
  getOrders(user.id, (error, orders) => {
    if (error) return console.log(error.message);
    getOrderDetails(orders[0].id, (error, details) => {
      if (error) return console.log(error.message);
      getDelivery(details.deliveryId, (error, delivery) => {
        if (error) return console.log(error.message);
        console.log('Статус доставки:', delivery.status);
      });
    });
  });
});
```

Це називають **callback hell** або «піраміда приреченості» (pyramid of doom):

- код «їде» вправо, його важко читати;
- обробку помилок треба дублювати на кожному рівні;
- важко запустити кілька операцій паралельно і дочекатися всіх.

Рішення — **Promises**.

### Promise: що це

**Promise (проміс, «обіцянка»)** — об'єкт, що представляє результат асинхронної операції, якого **ще немає**, але колись буде (або буде помилка).

**Аналогія:** у фудкорті вам дають пейджер. Їжі ще немає, але пейджер — «обіцянка», що вона буде. Коли їжа готова, пейджер вібрує (успіх). Або вам кажуть «вибачте, закінчилось» (помилка).

Проміс має три стани:

| Стан | Значення |
|---|---|
| `pending` | очікування — операція ще триває |
| `fulfilled` | виконано успішно — є результат (value) |
| `rejected` | відхилено — є помилка (reason) |

`fulfilled` і `rejected` разом називають **settled** («завершений»). Перехід стану відбувається **лише один раз**: завершений проміс уже не змінюється.

### Створення Promise

```js
const orderCoffee = (type) =>
  new Promise((resolve, reject) => {
    console.log(`Готуємо ${type}...`);

    setTimeout(() => {
      if (type === 'раф') {
        reject(new Error('Вершки закінчились'));
        return;
      }
      resolve(`${type} готове ☕`);
    }, 1000);
  });
```

- `new Promise(executor)` — executor-функція запускається **одразу і синхронно**.
- `resolve(value)` — переводить проміс у `fulfilled` зі значенням `value`.
- `reject(error)` — переводить у `rejected`. Передавайте об'єкт `Error`, а не рядок, — так буде stack trace.

Готові проміси можна створити й без executor:

```js
Promise.resolve(42);                    // одразу fulfilled зі значенням 42
Promise.reject(new Error('Упс'));       // одразу rejected
```

### then, catch, finally

```js
orderCoffee('лате')
  .then((result) => {
    console.log('Успіх:', result);
  })
  .catch((error) => {
    console.log('Помилка:', error.message);
  })
  .finally(() => {
    console.log('Дякуємо, що завітали!');
  });
// Готуємо лате...
// (1 с) Успіх: лате готове ☕
// Дякуємо, що завітали!

orderCoffee('раф')
  .then((result) => console.log('Успіх:', result))
  .catch((error) => console.log('Помилка:', error.message))
  .finally(() => console.log('Дякуємо, що завітали!'));
// Готуємо раф...
// (1 с) Помилка: Вершки закінчились
// Дякуємо, що завітали!
```

| Метод | Коли викликається | Типове використання |
|---|---|---|
| `.then(onFulfilled)` | проміс виконано успішно | обробити результат |
| `.catch(onRejected)` | проміс відхилено (або помилка в попередньому `then`) | показати помилку |
| `.finally(onFinally)` | у будь-якому випадку | сховати індикатор завантаження |

> 💡 `finally` не отримує ні результату, ні помилки — він для «прибирання»: вимкнути спінер, розблокувати кнопку.

### Ланцюжки промісів

`then` **завжди повертає новий проміс**. Те, що ви повертаєте (`return`) з `then`, стає значенням для наступного `then`. Якщо повернути проміс — наступний `then` дочекається його.

```js
Promise.resolve(2)
  .then((n) => n * 10)          // 20
  .then((n) => n + 1)           // 21
  .then((n) => console.log(n)); // 21
```

Переписуємо callback hell з функціями, що повертають проміси:

```js
const delay = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

const getUser = (id) => delay(300).then(() => ({ id, name: 'Олена' }));
const getOrders = (userId) =>
  delay(300).then(() => [{ id: 101, userId }, { id: 102, userId }]);
const getDelivery = (orderId) =>
  delay(300).then(() => ({ orderId, status: 'В дорозі 🚚' }));

getUser(1)
  .then((user) => {
    console.log('Користувач:', user.name);
    return getOrders(user.id); // повертаємо проміс!
  })
  .then((orders) => {
    console.log('Замовлень:', orders.length);
    return getDelivery(orders[0].id);
  })
  .then((delivery) => {
    console.log('Статус доставки:', delivery.status);
  })
  .catch((error) => {
    console.log('Щось пішло не так:', error.message); // один catch на весь ланцюжок
  });
// Користувач: Олена
// Замовлень: 2
// Статус доставки: В дорозі 🚚
```

Код став «плоским», а помилку з будь-якого кроку перехопить один `catch`.

> ⚠️ **Забутий `return`** — найчастіша помилка в ланцюжках. Без нього наступний `then` отримає `undefined` і не чекатиме на внутрішній проміс.

Помилка, кинута через `throw` усередині `then`, теж відхиляє проміс:

```js
Promise.resolve({ temp: -300 })
  .then((weather) => {
    if (weather.temp < -273) {
      throw new Error('Некоректна температура');
    }
    return weather.temp;
  })
  .then((temp) => console.log(temp)) // пропускається
  .catch((error) => console.log(error.message)); // Некоректна температура
```

### Promise.all, allSettled, race, any

Часто треба запустити **кілька** асинхронних операцій **паралельно**. Для цього є статичні методи — усі приймають масив промісів.

```js
const fetchCity = (city, ms, fail = false) =>
  new Promise((resolve, reject) => {
    setTimeout(() => {
      if (fail) reject(new Error(`${city}: помилка сервера`));
      else resolve(`${city}: +${ms / 100}°C`);
    }, ms);
  });
```

**`Promise.all`** — чекає **всі**; результат — масив у тому самому порядку. Якщо **хоч один** відхилено — весь `all` одразу відхиляється.

```js
Promise.all([fetchCity('Київ', 1500), fetchCity('Львів', 1000)])
  .then((results) => console.log(results));
// (через 1.5 с, а не 2.5!) [ 'Київ: +15°C', 'Львів: +10°C' ]

Promise.all([fetchCity('Київ', 1500), fetchCity('Львів', 1000, true)])
  .then((results) => console.log(results))
  .catch((error) => console.log(error.message));
// (через 1 с) Львів: помилка сервера
```

**`Promise.allSettled`** — чекає **всі**, ніколи не відхиляється; повертає статус кожного.

```js
Promise.allSettled([fetchCity('Київ', 500), fetchCity('Львів', 300, true)])
  .then((results) => console.log(results));
// [
//   { status: 'fulfilled', value: 'Київ: +5°C' },
//   { status: 'rejected', reason: Error: Львів: помилка сервера ... }
// ]
```

**`Promise.race`** — результат **першого завершеного** (успіх чи помилка — неважливо). Класичне застосування — таймаут:

```js
const timeout = (ms) =>
  new Promise((_, reject) =>
    setTimeout(() => reject(new Error('Час очікування вичерпано')), ms),
  );

Promise.race([fetchCity('Київ', 3000), timeout(2000)])
  .then((result) => console.log(result))
  .catch((error) => console.log(error.message));
// (через 2 с) Час очікування вичерпано
```

**`Promise.any`** — результат **першого успішного**. Відхиляється, лише якщо **всі** відхилені (з помилкою `AggregateError`).

```js
Promise.any([
  fetchCity('Сервер A', 800, true),
  fetchCity('Сервер B', 1200),
  fetchCity('Сервер C', 1000),
]).then((result) => console.log(result));
// (через 1 с) Сервер C: +10°C
```

| Метод | Чекає | Успіх, коли | Помилка, коли | Приклад з життя |
|---|---|---|---|---|
| `all` | усі | усі успішні | перша помилка | завантажити профіль + замовлення + налаштування |
| `allSettled` | усі | завжди | ніколи | надіслати 10 повідомлень і показати звіт |
| `race` | першого | перший — успіх | перший — помилка | запит із таймаутом |
| `any` | першого успішного | хоч один успіх | усі помилки | найшвидший з дзеркальних серверів |

## 🛠 Практика в класі

### Завдання 1. Порядок виконання

Не запускаючи, запишіть порядок виводу. Потім перевірте в консолі та на [loupe](http://latentflip.com/loupe/) (для частини без промісів).

```js
console.log('A');

setTimeout(() => console.log('B'), 0);

new Promise((resolve) => {
  console.log('C');
  resolve();
}).then(() => console.log('D'));

setTimeout(() => {
  console.log('E');
  Promise.resolve().then(() => console.log('F'));
}, 0);

Promise.resolve()
  .then(() => console.log('G'))
  .then(() => console.log('H'));

console.log('I');
```

<details><summary>Рішення</summary>

```
A, C, I, D, G, H, B, E, F
```

- Синхронно: `A`, `C` (executor виконується одразу!), `I`.
- Мікрозадачі: `D`, `G`; після `G` у чергу додається `H` — він теж виконується до будь-якого таймера.
- Задача 1: `B`.
- Задача 2: `E`; вона додає мікрозадачу `F`, яка виконується одразу після цієї задачі.

</details>

### Завдання 2. Promise-обгортка `delay` і «завантаження» товарів

1. Напишіть `delay(ms)`, що повертає проміс, який виконується через `ms` мс.
2. Напишіть `loadProducts(category)`, яка через 1 с повертає масив товарів для категорій `'phones'` і `'laptops'`, а для іншої — відхиляє проміс з `Error('Категорію не знайдено')`.
3. Виведіть `Завантаження...`, потім товари або помилку, і в будь-якому випадку `Завантаження завершено`.

```js
const catalog = {
  phones: ['iPhone 16', 'Galaxy S25'],
  laptops: ['MacBook Air', 'ThinkPad X1'],
};
```

<details><summary>Рішення</summary>

```js
const catalog = {
  phones: ['iPhone 16', 'Galaxy S25'],
  laptops: ['MacBook Air', 'ThinkPad X1'],
};

const delay = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

const loadProducts = (category) =>
  delay(1000).then(() => {
    if (!catalog[category]) {
      throw new Error('Категорію не знайдено');
    }
    return catalog[category];
  });

const showCategory = (category) => {
  console.log('Завантаження...');
  return loadProducts(category)
    .then((products) => console.log('Товари:', products.join(', ')))
    .catch((error) => console.log('Помилка:', error.message))
    .finally(() => console.log('Завантаження завершено'));
};

showCategory('phones').then(() => showCategory('tablets'));
// Завантаження...
// Товари: iPhone 16, Galaxy S25
// Завантаження завершено
// Завантаження...
// Помилка: Категорію не знайдено
// Завантаження завершено
```

</details>

### Завдання 3. Від callback hell до промісів і `Promise.all`

Дано функції на callback-ах. Перепишіть їх так, щоб вони повертали проміси, потім:

1. послідовно отримайте користувача → його друзів і виведіть імена друзів;
2. паралельно завантажте профілі користувачів з id `1`, `2`, `3` через `Promise.all`.

```js
const users = { 1: 'Олена', 2: 'Максим', 3: 'Ірина' };
const friends = { 1: [2, 3], 2: [1], 3: [1, 2] };

function getUserCb(id, callback) {
  setTimeout(() => callback(null, { id, name: users[id] }), 300);
}
function getFriendIdsCb(userId, callback) {
  setTimeout(() => callback(null, friends[userId]), 300);
}
```

<details><summary>Рішення</summary>

```js
const users = { 1: 'Олена', 2: 'Максим', 3: 'Ірина' };
const friends = { 1: [2, 3], 2: [1], 3: [1, 2] };

const getUser = (id) =>
  new Promise((resolve, reject) => {
    setTimeout(() => {
      if (!users[id]) {
        reject(new Error(`Користувача ${id} не знайдено`));
        return;
      }
      resolve({ id, name: users[id] });
    }, 300);
  });

const getFriendIds = (userId) =>
  new Promise((resolve) => {
    setTimeout(() => resolve(friends[userId] ?? []), 300);
  });

// 1. Послідовно
getUser(1)
  .then((user) => {
    console.log('Користувач:', user.name);
    return getFriendIds(user.id);
  })
  .then((ids) => Promise.all(ids.map(getUser))) // друзів вантажимо паралельно
  .then((friendList) => {
    console.log('Друзі:', friendList.map((f) => f.name).join(', '));
  })
  .catch((error) => console.log(error.message));
// Користувач: Олена
// Друзі: Максим, Ірина

// 2. Паралельно
Promise.all([1, 2, 3].map(getUser)).then((list) => {
  console.log('Усі:', list.map((u) => u.name));
});
// Усі: [ 'Олена', 'Максим', 'Ірина' ]
```

</details>

## ❌ Типові помилки початківців

| Помилка | Чому | Як правильно |
|---|---|---|
| `const data = asyncFn(); console.log(data.name)` | Результату ще немає — повертається проміс або `undefined` | Обробляти результат у `then` (або `await`, урок 16) |
| Забутий `return` у `then` | Наступний `then` отримає `undefined` і не чекатиме | Завжди `return` проміс/значення з `then` |
| Відсутній `catch` | `Uncaught (in promise)` у консолі, користувач не бачить помилки | Один `catch` у кінці ланцюжка |
| Вкладені `then` всередині `then` | Та сама «піраміда», що й у callback hell | Повертати проміс і продовжувати ланцюжок |
| `reject('помилка')` рядком | Немає stack trace, `error.message` — `undefined` | `reject(new Error('помилка'))` |
| Думати, що `setTimeout(fn, 0)` виконається одразу | Callback чекає порожнього стеку і всіх мікрозадач | Пам'ятати порядок: sync → microtasks → tasks |
| Послідовні запити, коли вони незалежні | Сумарний час замість максимального | `Promise.all` для незалежних операцій |
| `Promise.all`, коли потрібні результати навіть з помилками | Одна помилка «губить» усі результати | `Promise.allSettled` |
| Довгий синхронний цикл на сторінці | Блокує стек — UI зависає | Розбивати роботу, виносити важке на сервер |

## 🏠 Домашнє завдання (~4 год)

Репозиторій `js-async-promises`, кожне завдання — окрема гілка і PR. Для кожного файлу наведіть у коментарях очікуваний вивід. Здати посилання на репозиторій.

### Завдання 1 (базовий). Event Loop — пояснити — ~45 хв

Складіть **3 власні** фрагменти коду (по 6–10 рядків) з `console.log`, `setTimeout`, `Promise.resolve().then`, `new Promise`. Для кожного в коментарі — порядок виводу і пояснення по кроках (call stack → microtasks → tasks). Один фрагмент має містити `setTimeout` всередині `then` і `then` всередині `setTimeout`.

### Завдання 2 (базовий). Таймер приготування замовлення — ~45 хв

Напишіть `cookDish(name, minutes)` (1 хвилина = 100 мс), що повертає проміс. Якщо `minutes > 30` — відхиляє з помилкою «Занадто довго». Виведіть ланцюжком: «Починаємо борщ» → «Борщ готовий» → «Починаємо вареники» → «Вареники готові» → «Обід подано!». Для невдалої страви — повідомлення про помилку, а `finally` — «Кухня закрита».

### Завдання 3 (середній). Callback hell → Promises — ~1 год

Дано (скопіюйте в `task3.js`):

```js
function login(email, cb) {
  setTimeout(() => {
    if (!email.includes('@')) return cb(new Error('Некоректний email'));
    cb(null, { userId: 7, email });
  }, 400);
}
function getCart(userId, cb) {
  setTimeout(() => cb(null, [{ title: 'Чашка', price: 150 }, { title: 'Чай', price: 90 }]), 400);
}
function applyPromo(items, code, cb) {
  setTimeout(() => {
    if (code !== 'SALE10') return cb(new Error('Промокод недійсний'));
    cb(null, items.map((i) => ({ ...i, price: Math.round(i.price * 0.9) })));
  }, 400);
}
```

1. Напишіть версію з вкладеними callback-ами: login → getCart → applyPromo → вивести суму.
2. Напишіть функцію `promisify(fn)`, яка перетворює error-first-callback функцію на функцію, що повертає проміс.
3. Перепишіть сценарій ланцюжком промісів з одним `catch`. Перевірте три випадки: успіх, поганий email, поганий промокод.

### Завдання 4 (середній). Комбінатори — ~1 год

Напишіть `fakeFetch(url, ms, shouldFail)` і продемонструйте на сценарії «дашборд погоди для 4 міст»:

- `Promise.all` — показати всі міста або помилку;
- `Promise.allSettled` — показати успішні міста і список міст з помилками;
- `Promise.race` + `timeout(1000)` — таймаут запиту;
- `Promise.any` — отримати дані з найшвидшого з трьох «дзеркал».

Виміряйте через `console.time` різницю між послідовним завантаженням і `Promise.all`.

### Завдання 5 (⭐ просунутий). Власний `promiseAll` — ~30 хв

Реалізуйте `promiseAll(promises)` без використання `Promise.all`: результати в правильному порядку, відхилення при першій помилці, порожній масив → одразу `[]`.

### Критерії оцінювання

| Критерій | Бали |
|---|:---:|
| Завдання 1: правильний порядок і покрокове пояснення для 3 фрагментів | 15 |
| Завдання 2: проміси, ланцюжок, `catch` і `finally` | 15 |
| Завдання 3: версія з callbacks, робочий `promisify`, плоский ланцюжок, 3 сценарії | 25 |
| Завдання 4: усі 4 комбінатори використано доречно, є вимір часу | 20 |
| ⭐ Завдання 5: `promiseAll` проходить усі 3 випадки | 5 |
| Помилки через `new Error`, немає «забутих» `return`, зрозумілі імена | 10 |
| Гілки + PR з описом за шаблоном | 10 |
| **Разом** | **100** |

## ❓ Питання для самоперевірки

1. Чим синхронний код відрізняється від асинхронного? Навіщо асинхронність у браузері?
2. Що таке call stack?
3. Хто насправді «відраховує» час у `setTimeout`?
4. Яка різниця між microtask queue і task queue? Що виконується раніше?
5. Чому `setTimeout(fn, 0)` не виконується одразу?
6. Що таке callback hell і які в нього недоліки?
7. Назвіть три стани промісу. Чи може проміс змінити стан двічі?
8. Що повертає `.then()` і як працюють ланцюжки?
9. Коли використати `Promise.all`, а коли `Promise.allSettled`?
10. Чим `Promise.race` відрізняється від `Promise.any`?

<details><summary>Відповіді (для викладача)</summary>

1. Синхронний виконується рядок за рядком і блокує подальший код; асинхронний запускає операцію і продовжує роботу, а результат обробляється пізніше. У браузері це не дає UI «замерзнути» під час запитів і таймерів.
2. Структура (стек), що зберігає функції, які виконуються зараз; остання додана виконується першою (LIFO).
3. Середовище — Web API браузера (або Node.js), а не сам рушій JS.
4. Мікрозадачі — callbacks промісів (`then/catch/finally`, `await`); задачі — `setTimeout`, події. Після кожної задачі виконуються **всі** мікрозадачі, тож мікрозадачі раніше.
5. Callback потрапляє в task queue і чекає, поки спорожніє стек і виконаються всі мікрозадачі.
6. Глибоко вкладені callback-и для послідовних асинхронних кроків: погана читабельність, дубльована обробка помилок, складно паралелити.
7. `pending`, `fulfilled`, `rejected`. Ні — після settled стан незмінний.
8. Новий проміс; значення, повернуте з callback-а `then`, передається в наступний `then`; якщо повернуто проміс — ланцюжок чекає на нього.
9. `all` — коли потрібні всі результати і будь-яка помилка робить результат непотрібним; `allSettled` — коли треба знати результат кожної операції незалежно від помилок.
10. `race` завершується першим settled промісом (навіть помилкою); `any` — першим fulfilled, помилки ігнорує, доки не впадуть усі.

</details>

## 📚 Корисні ресурси

- [javascript.info (uk): Вступ: колбеки](https://uk.javascript.info/callbacks)
- [javascript.info (uk): Проміси](https://uk.javascript.info/promise-basics)
- [javascript.info (uk): Ланцюжок промісів](https://uk.javascript.info/promise-chaining)
- [javascript.info (uk): Promise API](https://uk.javascript.info/promise-api)
- [javascript.info (uk): Цикл подій: мікрозавдання та макрозавдання](https://uk.javascript.info/event-loop)
- [MDN: Using promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises)
- [MDN: The event loop](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Event_loop)
- [Loupe — візуалізація Event Loop](http://latentflip.com/loupe/)
- [Відео: Philip Roberts — What the heck is the event loop anyway?](https://www.youtube.com/watch?v=8aGhZQkoFbQ)

**Наступний урок:** [16-async-await-fetch.md](16-async-await-fetch.md) — Async/Await, fetch + підсумковий проєкт модуля
