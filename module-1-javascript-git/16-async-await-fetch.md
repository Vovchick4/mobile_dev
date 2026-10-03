# Урок 16. Async/Await, fetch + підсумковий проєкт модуля

> **Модуль 1. Фундамент JavaScript та Git** · Аудиторно: 2 год · Самостійно: 8 год

## 🎯 Мета уроку

Навчитися писати асинхронний код у сучасному стилі `async/await`, отримувати дані з реального API через `fetch`, правильно обробляти помилки й стани завантаження — і застосувати все вивчене в модулі в підсумковому командному проєкті.

**Після уроку студент зможе:**

- переписати ланцюжок промісів на `async/await` і обробити помилки через `try/catch/finally`;
- виконати GET і POST запити через `fetch`, перевірити `response.ok` і розпарсити JSON;
- відрізнити мережеву помилку від HTTP-помилки (404, 500) і показати користувачу зрозуміле повідомлення;
- реалізувати стани інтерфейсу: завантаження, помилка, порожній результат, дані;
- запускати незалежні запити паралельно через `Promise.all` з `await`;
- спланувати та розпочати командний проєкт на Vanilla JS за GitHub Flow з Issues, PR і code review.

## 📋 Передумови

- Урок 08: об'єкти, деструктуризація, JSON (`JSON.parse`, `JSON.stringify`).
- Уроки 10–12: GitHub, гілки, Pull Requests, Issues, Projects.
- Урок 13: closures.
- Урок 15: Event Loop, Promises, `then/catch/finally`, `Promise.all`.

## ⏱ План заняття (для викладача)

| Час | Етап | Що робимо |
|---|---|---|
| 0:00–0:10 | Розминка | Ланцюжок промісів з уроку 15 на дошці — «як зробити його схожим на звичайний код?» |
| 0:10–0:30 | Теорія | `async/await`, `try/catch/finally`, послідовне vs паралельне виконання |
| 0:30–0:50 | Теорія + демо | `fetch`, JSONPlaceholder, `response.ok`, типи помилок, POST-запит |
| 0:50–1:05 | Теорія + демо | Мінімум DOM для проєкту, стани завантаження, `Promise.all` з `await` |
| 1:05–1:40 | Практика | Завдання 1–2: список користувачів і пости з JSONPlaceholder |
| 1:40–1:55 | Підсумковий проєкт | Презентація ТЗ, формування команд, Завдання 3 — kick-off репозиторію |
| 1:55–2:00 | Підсумок | Дедлайни, формат захисту, питання |

## 📖 Теорія

### async/await: проміси, що читаються як звичайний код

У уроці 15 ми писали ланцюжки `then`. `async/await` — це **синтаксис поверх промісів**, з яким асинхронний код виглядає як синхронний.

```js
const delay = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

// Через then
function showOrderThen() {
  return delay(500)
    .then(() => 'Піца')
    .then((dish) => console.log(`Готово: ${dish}`));
}

// Через async/await — те саме
async function showOrder() {
  await delay(500);
  const dish = 'Піца';
  console.log(`Готово: ${dish}`);
}

showOrder(); // (через 0.5 с) Готово: Піца
```

Два правила:

1. **`async`** перед функцією означає: функція **завжди повертає проміс**. Значення з `return` стає результатом промісу.
2. **`await`** можна писати всередині `async`-функції (і на верхньому рівні ES-модулів). Він «ставить функцію на паузу», доки проміс не завершиться, і повертає його значення.

```js
async function getNumber() {
  return 42;
}

console.log(getNumber()); // Promise { 42 }
getNumber().then((n) => console.log(n)); // 42

const arrowVersion = async () => 'теж async';
```

> 💡 `await` не блокує весь JavaScript! Пауза стосується лише цієї функції — решта коду і UI продовжують працювати. Технічно продовження функції після `await` потрапляє в **microtask queue**.

```js
async function task() {
  console.log('2. Початок task');
  await null;
  console.log('4. Після await');
}

console.log('1. Старт');
task();
console.log('3. Синхронний код продовжується');
// 1. Старт
// 2. Початок task
// 3. Синхронний код продовжується
// 4. Після await
```

### Обробка помилок: try / catch / finally

Відхилений проміс під `await` «кидає» помилку, як `throw`. Ловимо її звичною конструкцією `try/catch`:

```js
const orderCoffee = (type) =>
  new Promise((resolve, reject) => {
    setTimeout(() => {
      if (type === 'раф') reject(new Error('Вершки закінчились'));
      else resolve(`${type} готове ☕`);
    }, 500);
  });

async function makeOrder(type) {
  console.log('⏳ Готуємо...');
  try {
    const coffee = await orderCoffee(type);
    console.log('✅', coffee);
  } catch (error) {
    console.log('❌ Помилка:', error.message);
  } finally {
    console.log('Чек надруковано'); // виконується завжди
  }
}

await makeOrder('лате');
// ⏳ Готуємо...
// ✅ лате готове ☕
// Чек надруковано
await makeOrder('раф');
// ⏳ Готуємо...
// ❌ Помилка: Вершки закінчились
// Чек надруковано
```

(`await` на верхньому рівні працює в ES-модулях: `<script type="module">` або файл `.mjs` у Node.js.)

| then-стиль | async/await |
|---|---|
| `.then((x) => ...)` | `const x = await ...` |
| `.catch((e) => ...)` | `try { ... } catch (e) { ... }` |
| `.finally(() => ...)` | `finally { ... }` |

> ⚠️ Якщо `async`-функцію викликали, але ніхто не обробив її помилку (немає `try/catch` всередині і `.catch()`/`try` ззовні), у консолі буде `Uncaught (in promise) Error`.

### Послідовно чи паралельно?

```js
const delay = (ms) => new Promise((resolve) => setTimeout(resolve, ms));
const getWeather = async (city) => {
  await delay(1000);
  return `${city}: +20°C`;
};

// ❌ Послідовно: ~3 секунди, хоча запити незалежні
async function loadSequential() {
  console.time('послідовно');
  const kyiv = await getWeather('Київ');
  const lviv = await getWeather('Львів');
  const odesa = await getWeather('Одеса');
  console.log([kyiv, lviv, odesa]);
  console.timeEnd('послідовно'); // послідовно: ~3000ms
}

// ✅ Паралельно: ~1 секунда
async function loadParallel() {
  console.time('паралельно');
  const results = await Promise.all([
    getWeather('Київ'),
    getWeather('Львів'),
    getWeather('Одеса'),
  ]);
  console.log(results); // [ 'Київ: +20°C', 'Львів: +20°C', 'Одеса: +20°C' ]
  console.timeEnd('паралельно'); // паралельно: ~1000ms
}
```

Правило: якщо наступний запит **потребує результату** попереднього — `await` по черзі. Якщо запити **незалежні** — `Promise.all`.

> ⚠️ `await` усередині `forEach` не працює так, як очікують: `forEach` не чекає промісів. Для послідовного перебору — `for...of`, для паралельного — `Promise.all(array.map(...))`.

```js
const cities = ['Київ', 'Львів'];

// послідовно, по одному
for (const city of cities) {
  console.log(await getWeather(city));
}

// паралельно
const all = await Promise.all(cities.map(getWeather));
```

### fetch: запити до сервера

**API** (Application Programming Interface) — «вітрина» сервера, через яку програми обмінюються даними. Зазвичай фронтенд робить HTTP-запит на URL, а сервер відповідає даними у форматі **JSON**.

`fetch(url, options)` — вбудована функція браузера (і Node.js 18+), що надсилає HTTP-запит і повертає **проміс з об'єктом `Response`**.

Для практики використаємо **[JSONPlaceholder](https://jsonplaceholder.typicode.com/)** — безкоштовний тестовий API без реєстрації: `/users`, `/posts`, `/todos`, `/comments`.

```js
const response = await fetch('https://jsonplaceholder.typicode.com/users/1');
console.log(response.status); // 200
console.log(response.ok); // true

const user = await response.json(); // тіло відповіді → JS-об'єкт
console.log(user.name); // Leanne Graham
console.log(user.address.city); // Gwenborough
```

Чому **два** `await`? Спочатку приходять заголовки відповіді (статус), а тіло може ще завантажуватися. `response.json()` теж повертає проміс.

Корисні властивості та методи `Response`:

| Що | Значення |
|---|---|
| `response.status` | HTTP-код: 200, 201, 404, 500... |
| `response.ok` | `true`, якщо статус 200–299 |
| `response.json()` | проміс з розпарсеним JSON |
| `response.text()` | проміс з тілом як рядком |

HTTP-коди, які треба знати:

| Код | Значення | Приклад |
|---|---|---|
| 200 OK | Успіх | Отримали список постів |
| 201 Created | Створено | Додали новий todo |
| 400 Bad Request | Некоректний запит | Не передали обов'язкове поле |
| 401 / 403 | Не авторизовано / заборонено | Немає або неправильний API-ключ |
| 404 Not Found | Не знайдено | `/users/999` |
| 500 Server Error | Помилка сервера | Сервер «упав» |

Query-параметри (фільтри) додаються після `?`:

```js
const res = await fetch('https://jsonplaceholder.typicode.com/posts?userId=1');
const posts = await res.json();
console.log(posts.length); // 10
```

Якщо параметр вводить користувач (назва міста, пошуковий запит), кодуйте його, щоб пробіли та кирилиця не зламали URL:

```js
const query = 'Нью Йорк';
const url = `https://geocoding-api.open-meteo.com/v1/search?name=${encodeURIComponent(query)}&count=1`;
// або: const url = new URL('https://...'); url.searchParams.set('name', query);
```

### response.ok і обробка помилок

⚠️ **Найважливіше про fetch:** проміс `fetch` **відхиляється тільки при мережевій помилці** (немає інтернету, неправильний домен, CORS). Відповіді **404 і 500 — це не помилка для fetch**: проміс виконується успішно, просто `response.ok === false`.

```js
const res = await fetch('https://jsonplaceholder.typicode.com/users/999');
console.log(res.ok, res.status); // false 404
// catch НЕ спрацює, якщо не перевірити ok вручну!
```

Тому перевіряємо `response.ok` самі і кидаємо помилку. Зручно винести це в функцію-помічник, яку ви використаєте в проєкті:

```js
const API_URL = 'https://jsonplaceholder.typicode.com';

async function getJSON(path) {
  const response = await fetch(`${API_URL}${path}`);

  if (!response.ok) {
    throw new Error(`Помилка ${response.status}: не вдалося завантажити дані`);
  }

  return response.json();
}

async function showUser(id) {
  try {
    const user = await getJSON(`/users/${id}`);
    console.log(`👤 ${user.name} (${user.email})`);
  } catch (error) {
    console.log('❌', error.message);
  }
}

await showUser(1); // 👤 Leanne Graham (Sincere@april.biz)
await showUser(999); // ❌ Помилка 404: не вдалося завантажити дані
```

Типи помилок, які варто розрізняти:

| Ситуація | Що відбувається | Що показати користувачу |
|---|---|---|
| Немає інтернету / неправильний домен | `fetch` відхиляється з `TypeError: Failed to fetch` | «Перевірте підключення до інтернету» |
| 404 | `response.ok === false` | «Нічого не знайдено» |
| 500 | `response.ok === false` | «Сервер тимчасово недоступний, спробуйте пізніше» |
| Сервер не відповідає довго | Запит «висить» | Таймаут: `fetch(url, { signal: AbortSignal.timeout(5000) })` |
| Успіх, але масив порожній | `[]` | «За вашим запитом нічого не знайдено» (empty state) |

### POST-запит: надсилаємо дані

```js
async function createTodo(title) {
  const response = await fetch('https://jsonplaceholder.typicode.com/todos', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ title, completed: false, userId: 1 }),
  });

  if (!response.ok) {
    throw new Error(`Не вдалося створити задачу: ${response.status}`);
  }

  return response.json();
}

const newTodo = await createTodo('Вивчити fetch');
console.log(newTodo); // { title: 'Вивчити fetch', completed: false, userId: 1, id: 201 }
```

> 💡 JSONPlaceholder **імітує** збереження: відповідає `201` і повертає об'єкт з `id: 201`, але насправді нічого не зберігає. Для навчання це ідеально. Аналогічно працюють `PATCH`/`PUT` (оновлення) та `DELETE` (видалення) на `/todos/1`.

### Мінімум DOM для проєкту

Щоб вивести дані на сторінку, потрібно кілька інструментів DOM (Document Object Model — «дерево» HTML-елементів, доступне з JS):

```html
<form id="search-form">
  <input id="search-input" placeholder="Місто" required>
  <button type="submit">Пошук</button>
</form>
<p id="status"></p>
<ul id="results"></ul>
<script type="module" src="main.js"></script>
```

```js
// main.js
const form = document.querySelector('#search-form'); // знайти елемент
const input = document.querySelector('#search-input');
const statusEl = document.querySelector('#status');
const list = document.querySelector('#results');

form.addEventListener('submit', (event) => {
  event.preventDefault(); // не перезавантажувати сторінку
  const query = input.value.trim();
  statusEl.textContent = `Шукаємо: ${query}`; // безпечно вставити текст

  list.innerHTML = ''; // очистити список
  const li = document.createElement('li'); // створити елемент
  li.textContent = query;
  list.append(li); // додати на сторінку
});
```

| Інструмент | Для чого |
|---|---|
| `document.querySelector(css)` | знайти перший елемент за CSS-селектором |
| `el.addEventListener('click' / 'submit', fn)` | реагувати на дії користувача |
| `el.textContent = '...'` | вставити текст (безпечно) |
| `document.createElement('li')`, `el.append(child)` | створити й додати елемент |
| `el.innerHTML = ''` | очистити вміст |
| `el.classList.add/remove/toggle('hidden')` | показати/сховати через CSS-клас |
| `button.disabled = true` | заблокувати кнопку |

> ⚠️ Не вставляйте дані з API чи від користувача через `innerHTML` з шаблонним рядком (`innerHTML = \`<li>${title}</li>\``) — якщо там опиниться `<script>` чи `<img onerror=...>`, це **XSS-вразливість**. Для тексту використовуйте `textContent`.

### Стани завантаження (loading states)

Кожен запит у UI має **4 стани**. Хороший застосунок показує кожен із них:

| Стан | Що бачить користувач |
|---|---|
| ⏳ loading | «Завантаження...», спінер або скелетон; кнопка заблокована |
| ❌ error | Зрозуміле повідомлення + можливість повторити |
| 📭 empty | «Нічого не знайдено» |
| ✅ success | Дані |

```js
const API_URL = 'https://jsonplaceholder.typicode.com';
const button = document.querySelector('#load-btn');
const statusEl = document.querySelector('#status');
const list = document.querySelector('#todos');

async function loadTodos() {
  // 1. loading
  button.disabled = true;
  statusEl.textContent = '⏳ Завантаження...';
  list.innerHTML = '';

  try {
    const response = await fetch(`${API_URL}/todos?userId=1&_limit=5`);
    if (!response.ok) {
      throw new Error(`HTTP ${response.status}`);
    }
    const todos = await response.json();

    // 2. empty
    if (todos.length === 0) {
      statusEl.textContent = '📭 Задач немає';
      return;
    }

    // 3. success
    statusEl.textContent = '';
    todos.forEach((todo) => {
      const li = document.createElement('li');
      li.textContent = `${todo.completed ? '✅' : '⬜'} ${todo.title}`;
      list.append(li);
    });
  } catch (error) {
    // 4. error
    statusEl.textContent = '❌ Не вдалося завантажити задачі. Спробуйте ще раз.';
    console.error(error);
  } finally {
    button.disabled = false; // завжди розблоковуємо кнопку
  }
}

button.addEventListener('click', loadTodos);
```

### Паралельні запити з fetch

Сторінка профілю: користувач, його пости і todo — три незалежні запити.

```js
const API_URL = 'https://jsonplaceholder.typicode.com';

async function getJSON(path) {
  const response = await fetch(`${API_URL}${path}`);
  if (!response.ok) throw new Error(`HTTP ${response.status} для ${path}`);
  return response.json();
}

async function loadProfile(userId) {
  try {
    const [user, posts, todos] = await Promise.all([
      getJSON(`/users/${userId}`),
      getJSON(`/posts?userId=${userId}`),
      getJSON(`/todos?userId=${userId}`),
    ]);

    const doneCount = todos.filter((t) => t.completed).length;
    console.log(`${user.name}: постів — ${posts.length}, виконано задач — ${doneCount}/${todos.length}`);
  } catch (error) {
    console.log('Профіль недоступний:', error.message);
  }
}

await loadProfile(1); // Leanne Graham: постів — 10, виконано задач — 11/20
```

Деструктуризація масиву `[user, posts, todos]` бере результати в тому ж порядку, що й запити. Якщо деякі блоки сторінки можуть показатися незалежно від інших — використайте `Promise.allSettled`.

## 🛠 Практика в класі

Для практики створіть папку з `index.html` (`<script type="module" src="main.js">`) і відкрийте через розширення **Live Server** у VS Code. Завдання 1 можна виконувати і в Node.js 18+ (файл `.mjs`).

### Завдання 1. З then на async/await + fetch

Перепишіть код на `async/await` з `try/catch`, додайте перевірку `response.ok`, і виведіть заголовки перших 3 постів користувача.

```js
function showPosts(userId) {
  fetch(`https://jsonplaceholder.typicode.com/posts?userId=${userId}`)
    .then((res) => res.json())
    .then((posts) => {
      posts.slice(0, 3).forEach((p) => console.log('•', p.title));
    })
    .catch((err) => console.log('Помилка', err));
}
showPosts(1);
```

Перевірте зі шляхом `/postsss` — має з'явитися ваше повідомлення про помилку 404.

<details><summary>Рішення</summary>

```js
const API_URL = 'https://jsonplaceholder.typicode.com';

async function showPosts(userId) {
  try {
    const response = await fetch(`${API_URL}/posts?userId=${userId}`);
    if (!response.ok) {
      throw new Error(`Сервер відповів зі статусом ${response.status}`);
    }
    const posts = await response.json();
    posts.slice(0, 3).forEach((post) => console.log('•', post.title));
  } catch (error) {
    console.log('❌ Не вдалося завантажити пости:', error.message);
  }
}

await showPosts(1);
// • sunt aut facere repellat provident occaecati excepturi optio reprehenderit
// • qui est esse
// • ea molestias quasi exercitationem repellat qui ipsa sit aut
```

</details>

### Завдання 2. Довідник користувачів з постами

Створіть сторінку, яка:

1. при завантаженні показує «⏳ Завантаження...» і виводить список користувачів (`/users`) — кнопки з іменами;
2. при кліку на користувача **паралельно** завантажує його дані (`/users/:id`) і пости (`/posts?userId=:id`) і показує ім'я, місто, компанію та заголовки постів;
3. обробляє помилки (виведіть повідомлення в `#status`) і блокує кнопки під час завантаження.

```html
<!-- index.html -->
<!DOCTYPE html>
<html lang="uk">
<head>
  <meta charset="UTF-8">
  <title>Користувачі</title>
</head>
<body>
  <h1>Користувачі</h1>
  <div id="users"></div>
  <p id="status"></p>
  <section id="details"></section>
  <script type="module" src="main.js"></script>
</body>
</html>
```

<details><summary>Рішення</summary>

```js
// main.js
const API_URL = 'https://jsonplaceholder.typicode.com';
const usersEl = document.querySelector('#users');
const statusEl = document.querySelector('#status');
const detailsEl = document.querySelector('#details');

async function getJSON(path) {
  const response = await fetch(`${API_URL}${path}`);
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  return response.json();
}

const setButtonsDisabled = (disabled) => {
  usersEl.querySelectorAll('button').forEach((btn) => {
    btn.disabled = disabled;
  });
};

function renderDetails(user, posts) {
  detailsEl.innerHTML = '';

  const title = document.createElement('h2');
  title.textContent = user.name;

  const info = document.createElement('p');
  info.textContent = `🏙 ${user.address.city} · 🏢 ${user.company.name}`;

  const list = document.createElement('ul');
  posts.forEach((post) => {
    const li = document.createElement('li');
    li.textContent = post.title;
    list.append(li);
  });

  detailsEl.append(title, info, list);
}

async function showUser(id) {
  statusEl.textContent = '⏳ Завантаження профілю...';
  setButtonsDisabled(true);
  try {
    const [user, posts] = await Promise.all([
      getJSON(`/users/${id}`),
      getJSON(`/posts?userId=${id}`),
    ]);
    renderDetails(user, posts);
    statusEl.textContent = '';
  } catch (error) {
    statusEl.textContent = `❌ Не вдалося завантажити профіль (${error.message})`;
  } finally {
    setButtonsDisabled(false);
  }
}

async function init() {
  statusEl.textContent = '⏳ Завантаження...';
  try {
    const users = await getJSON('/users');
    users.forEach((user) => {
      const button = document.createElement('button');
      button.textContent = user.name;
      button.addEventListener('click', () => showUser(user.id)); // closure пам'ятає user
      usersEl.append(button);
    });
    statusEl.textContent = '';
  } catch (error) {
    statusEl.textContent = `❌ Не вдалося завантажити користувачів (${error.message})`;
  }
}

init();
```

</details>

### Завдання 3. Kick-off підсумкового проєкту

У командах (див. ТЗ нижче):

1. Тімлід створює **публічний** репозиторій, додає учасників як collaborators, вмикає branch protection для `main` (1 approval), додає шаблон PR з уроку 12.
2. Команда обирає варіант проєкту і створює дошку GitHub Projects.
3. Розбиває роботу на 8–12 Issues (по одному на функцію) і розподіляє їх між учасниками.
4. Перший PR — каркас проєкту (`index.html`, `style.css`, `main.js`, `api.js`, `README.md`) — проходить рев'ю і мерджиться ще на уроці.

**Очікуваний результат:** викладач бачить репозиторій із захищеним `main`, дошкою задач і першим змердженим PR.

<details><summary>Рішення</summary>

Приклад розбиття на Issues для «Погодного застосунку»:

```
#1  Каркас проєкту: HTML-розмітка, підключення модулів, README         → тімлід
#2  api.js: getJSON з перевіркою response.ok і таймаутом                → учасник A
#3  Пошук міста через Geocoding API                                     → учасник A
#4  Поточна погода для обраного міста                                   → учасник B
#5  Прогноз на 5 днів (картки)                                          → учасник B
#6  Стани UI: loading / error / empty                                   → учасник C
#7  Порівняння 3 міст (паралельні запити, Promise.all)                  → учасник C
#8  Історія пошуку (closure, без дублікатів)                            → учасник A
#9  Адаптивні стилі (мобільна версія)                                   → учасник B
#10 Деплой на GitHub Pages, посилання в README                          → тімлід
```

Структура файлів:

```
weather-app/
├── index.html
├── style.css
├── main.js        # обробники подій, з'єднує все разом
├── api.js         # функції запитів (export async function ...)
├── ui.js          # функції рендеру і станів
├── .github/
│   └── pull_request_template.md
└── README.md
```

</details>

### 🏁 Підсумковий проєкт Модуля 1

#### Ідея

Командою з **3–4 студентів** створити веб-застосунок на **Vanilla JavaScript** (без фреймворків), що працює з реальним публічним API, і розробити його так, як у справжній команді: Issues → гілки → Pull Requests → code review → merge.

#### Варіанти (оберіть один або запропонуйте свій викладачу)

| Варіант | API (безкоштовно, без ключа) | Основні функції |
|---|---|---|
| 🌤 Weather App | [Open-Meteo](https://open-meteo.com/en/docs) + [Geocoding API](https://open-meteo.com/en/docs/geocoding-api) | пошук міста, поточна погода, прогноз на кілька днів, порівняння міст |
| 🎬 Movie / TV Search | [TVmaze API](https://www.tvmaze.com/api) | пошук серіалів, картка з деталями, акторський склад, список «Хочу подивитися» |
| ✅ Todo Manager | [JSONPlaceholder](https://jsonplaceholder.typicode.com/guide/) | список задач користувача, додавання/видалення/позначення (POST/PATCH/DELETE), фільтри |
| 🌍 Countries Explorer | [REST Countries](https://restcountries.com/) | пошук країни, фільтр за регіоном, сусідні країни, порівняння |

Приклади запитів (перевірте в браузері):

```
https://geocoding-api.open-meteo.com/v1/search?name=Kyiv&count=1&language=uk
https://api.open-meteo.com/v1/forecast?latitude=50.45&longitude=30.52&current=temperature_2m,wind_speed_10m&daily=temperature_2m_max,temperature_2m_min&timezone=auto
https://api.tvmaze.com/search/shows?q=office
https://jsonplaceholder.typicode.com/todos?userId=1
https://restcountries.com/v3.1/name/ukraine
```

#### Функціональні вимоги (обов'язкові)

1. Користувач вводить запит / обирає дію → застосунок виконує запит до API і показує результат.
2. Щонайменше **3 різні екрани чи блоки даних** (наприклад: список результатів, деталі, додатковий блок).
3. Усі **4 стани UI** для кожного запиту: loading, error (з кнопкою «Спробувати ще раз»), empty, success.
4. Принаймні в одному місці — **паралельні запити** через `Promise.all` або `Promise.allSettled`.
5. Валідація вводу: порожній рядок не надсилається, пробіли обрізаються.
6. Адаптивна верстка: коректно виглядає на ширині 375 px (телефон) і 1280 px (ноутбук).

#### Технічні вимоги

- Лише `const`/`let`, arrow functions, шаблонні рядки, деструктуризація, методи масивів (`map`, `filter`, `find`, `reduce`).
- Код розбитий на **ES-модулі** (`<script type="module">`, `import`/`export`): мінімум `api.js`, `ui.js`, `main.js`.
- Усі запити — `async/await` + `try/catch`, перевірка `response.ok` у спільній функції `getJSON`.
- Дані з API виводяться через `textContent` / `createElement` (без `innerHTML` з даними — захист від XSS).
- Щонайменше **одне свідоме використання closure** (історія пошуку, лічильник, фабрика функцій) — покажіть на захисті.
- Немає помилок у консолі, немає закоментованого «мертвого» коду і зайвих `console.log`.
- ⭐ Бонус: збереження обраного/історії в `localStorage` (`localStorage.setItem('key', JSON.stringify(data))`), debounce для пошуку, таймаут через `AbortSignal.timeout`.

#### Вимоги до Git-процесу

- Публічний репозиторій, захищений `main` (Require a pull request, 1 approval).
- GitHub Projects дошка: Todo / In Progress / In Review / Done, усі задачі — Issues з описом і assignee.
- **Кожна** функція — окрема гілка (`feature/...`, `fix/...`) і PR з описом за шаблоном і `Closes #N`.
- Кожен учасник: **≥ 3 змерджені PR** і **≥ 3 проведені рев'ю** з конструктивними коментарями.
- Коміти за Conventional Commits (`feat:`, `fix:`, `refactor:`, `docs:`, `style:`).
- Жодного прямого push у `main`; force push заборонено.
- `README.md`: назва, скріншот, посилання на демо, опис функцій, використане API, як запустити локально, склад команди і хто що робив.
- Деплой на **GitHub Pages**: Settings → Pages → Source: *Deploy from a branch* → `main` / `(root)` → Save. Через 1–2 хв застосунок доступний за адресою `https://<user>.github.io/<repo>/`.

#### Терміни

| Етап | Коли | Результат |
|---|---|---|
| Kick-off | На уроці 16 | Репозиторій, дошка, Issues, перший PR |
| Чекпойнт | +4 дні | Основний сценарій працює, ≥ 50 % Issues закрито |
| Code freeze | +8 днів | Усі PR змерджені, деплой працює |
| Захист | Перше заняття Модуля 2 або окремий слот | Демо + питання |

#### Критерії оцінювання проєкту

| Критерій | Бали |
|---|:---:|
| **Функціональність:** усі обов'язкові функції працюють у задеплоєній версії | 20 |
| **Робота з API:** `async/await`, `try/catch`, `response.ok`, паралельні запити | 15 |
| **Стани UI:** loading / error / empty / success для кожного запиту | 10 |
| **Якість коду:** модулі, зрозумілі імена, без дублювання, closure, без XSS | 15 |
| **Git-процес:** Issues, гілки, PR з описами, `Closes #N`, дошка в актуальному стані | 15 |
| **Code review:** змістовні коментарі, виправлення за рев'ю, ввічливий тон | 10 |
| **README і деплой:** повний README, робоче посилання на GitHub Pages | 5 |
| **Захист:** демо, відповіді на питання | 10 |
| **Разом** | **100** |
| ⭐ Бонус: `localStorage`, debounce, таймаут, власний додатковий функціонал | до +10 |

**Індивідуальна оцінка** = командна оцінка × коефіцієнт внеску (0.7–1.1). Коефіцієнт викладач визначає за історією PR, рев'ю та відповідями на захисті. Учасник без жодного змердженого PR проєкт не здав.

#### Формат захисту (15 хв на команду)

1. **Демо (5 хв).** Відкрити задеплоєну версію і пройти основний сценарій. Показати стани помилки й порожнього результату (наприклад, неіснуюче місто, вимкнений інтернет у DevTools → Network → Offline).
2. **Процес (3 хв).** Показати дошку Projects, список закритих PR, один приклад PR з рев'ю, де код змінився після коментарів.
3. **Код і питання (6 хв).** Кожен учасник пояснює свій фрагмент коду і відповідає на 1–2 питання викладача з тем модуля, наприклад:
   - «Що станеться, якщо сервер поверне 404, — де це обробляється?»
   - «Покажіть closure у вашому коді. Що саме він "пам'ятає"?»
   - «Чому тут `Promise.all`, а не послідовні `await`?»
   - «Яке значення `this` у цьому обробнику?»
   - «Як ви розв'язували конфлікт у PR №…?»
4. **Ретроспектива (1 хв).** Що вдалося, що зробили б інакше.

## ❌ Типові помилки початківців

| Помилка | Чому | Як правильно |
|---|---|---|
| `await` у звичайній (не `async`) функції | `SyntaxError` | Позначити функцію `async` або використати модуль |
| Забутий `await` перед `fetch` / `response.json()` | Отримуємо `Promise`, а не дані: `data.map is not a function` | `const data = await response.json()` |
| Не перевіряти `response.ok` | 404/500 не потрапляють у `catch`, застосунок показує «порожнечу» | `if (!response.ok) throw new Error(...)` |
| Немає `try/catch` | `Uncaught (in promise)`, користувач не бачить помилки | `try/catch` у кожній функції, що керує UI |
| Послідовні `await` для незалежних запитів | Повільно — час додається | `await Promise.all([...])` |
| `await` всередині `forEach` | `forEach` не чекає промісів | `for...of` або `Promise.all(arr.map(...))` |
| Кнопка не блокується під час запиту | Подвійні запити, «стрибаючі» результати | `button.disabled = true` + розблокування у `finally` |
| `innerHTML` з даними з API | XSS-вразливість | `textContent`, `createElement` |
| Пошуковий запит без `encodeURIComponent` | Пробіли / кирилиця ламають URL | `encodeURIComponent(query)` або `URLSearchParams` |
| Відкривати `index.html` подвійним кліком з ES-модулями | Браузер блокує модулі з `file://` (CORS) | Live Server або GitHub Pages |
| Уся команда пише в один файл `main.js` | Постійні конфлікти | Розбити на модулі, розподілити задачі за файлами |

## 🏠 Домашнє завдання (~8 год)

Основна частина — підсумковий проєкт модуля (ТЗ вище). Здавання: посилання на репозиторій і на GitHub Pages у навчальній системі (один раз від команди) + індивідуальний звіт.

### Завдання 1 (базовий). Тренування fetch — ~1 год (індивідуально)

Репозиторій `js-fetch-practice`, гілка + PR. Напишіть функції з `async/await` та обробкою помилок:

- `getUserTodos(userId)` — повертає `{ done, total }` для задач користувача;
- `getPostWithComments(postId)` — паралельно завантажує пост і коментарі (`/posts/:id/comments`), повертає `{ title, commentsCount }`;
- `createPost(title, body)` — POST на `/posts`, повертає створений об'єкт.

Кожна функція кидає зрозумілу помилку при `!response.ok`. Покажіть виклики та очікуваний вивід у коментарях.

### Завдання 2 (середній). Підсумковий проєкт: своя частина функціоналу — ~5 год (команда)

Реалізуйте призначені вам Issues за ТЗ: щонайменше 3 змерджені PR з описом і `Closes #N`, усі стани UI для ваших запитів.

### Завдання 3 (середній). Code review у команді — ~1 год (індивідуально)

Проведіть щонайменше 3 рев'ю PR одногрупників: коментарі до рядків, хоча б один suggestion, обґрунтоване Approve / Request changes.

### Завдання 4 (⭐ просунутий). Покращення проєкту — ~1 год

Оберіть одне або більше: збереження історії / обраного в `localStorage`; debounce пошуку (запит через 500 мс після останнього натискання — closure + `setTimeout`/`clearTimeout`); таймаут запиту через `AbortSignal.timeout(5000)` з окремим повідомленням; скелетон-завантаження замість тексту.

### Критерії оцінювання

Проєкт оцінюється за таблицею «Критерії оцінювання проєкту» вище (100 балів + до 10 бонусних) з індивідуальним коефіцієнтом. Завдання 1 є обов'язковою умовою допуску до захисту:

| Умова допуску | Так/Ні |
|---|:---:|
| Завдання 1: три функції працюють, `response.ok` перевіряється, PR змерджено | ✔ |
| Індивідуально: ≥ 3 змерджені PR у проєкті | ✔ |
| Індивідуально: ≥ 3 проведені рев'ю | ✔ |

## ❓ Питання для самоперевірки

1. Що повертає будь-яка `async`-функція?
2. Що робить `await` і чи блокує він увесь JavaScript?
3. Як обробити помилку в `async`-функції?
4. Чому `fetch` не потрапляє в `catch` при відповіді 404? Як це виправити?
5. Навіщо два `await`: для `fetch` і для `response.json()`?
6. Як виконати три незалежні запити паралельно з `async/await`?
7. Чому `await` усередині `forEach` не працює як очікується?
8. Які 4 стани UI має кожен запит і що показувати в кожному?
9. Як надіслати POST-запит з JSON-тілом?
10. Чому не можна вставляти дані з API через `innerHTML`?

<details><summary>Відповіді (для викладача)</summary>

1. Проміс. Значення з `return` стає результатом промісу, кинута помилка — його відхиленням.
2. Призупиняє виконання **поточної async-функції**, доки проміс не завершиться, і повертає його значення (або кидає помилку). Решта коду і UI продовжують працювати; продовження функції виконується як мікрозадача.
3. `try/catch` (і `finally` для прибирання) всередині функції, або `.catch()` на проміс, який вона повертає.
4. `fetch` відхиляється лише при мережевих помилках; 404/500 — валідні HTTP-відповіді. Треба перевіряти `response.ok` і кидати `Error` вручну.
5. Перший чекає на заголовки відповіді (статус), другий — на завантаження й парсинг тіла; `response.json()` теж асинхронний.
6. `const [a, b, c] = await Promise.all([fetchA(), fetchB(), fetchC()])`.
7. `forEach` ігнорує проміси, які повертає callback, і не чекає їх; використовуйте `for...of` (послідовно) або `Promise.all(arr.map(...))` (паралельно).
8. loading (індикатор, заблокована кнопка), error (зрозуміле повідомлення + повтор), empty («нічого не знайдено»), success (дані).
9. `fetch(url, { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify(data) })` + перевірка `response.ok`.
10. Якщо в даних є HTML/JS (`<img src=x onerror=...>`), браузер його виконає — XSS. `textContent` вставляє все як текст.

</details>

## 📚 Корисні ресурси

- [javascript.info (uk): Async/await](https://uk.javascript.info/async-await)
- [javascript.info (uk): Fetch](https://uk.javascript.info/fetch)
- [MDN: Using the Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)
- [MDN: async function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function)
- [MDN: Response.ok](https://developer.mozilla.org/en-US/docs/Web/API/Response/ok)
- [MDN: JavaScript modules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules)
- [MDN: Introduction to the DOM](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model/Introduction)
- [JSONPlaceholder Guide](https://jsonplaceholder.typicode.com/guide/)
- [GitHub Docs: Quickstart for GitHub Pages](https://docs.github.com/en/pages/quickstart)

**Наступний урок:** [../module-2-typescript-react/01-typescript-intro.md](../module-2-typescript-react/01-typescript-intro.md) — Вступ у TypeScript: навіщо, налаштування, базові типи
