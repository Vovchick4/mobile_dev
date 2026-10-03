# Урок 09. useEffect Deep Dive: side effects, cleanup, fetching

> **Модуль 2. TypeScript та Основи React** · Аудиторно: 2 год · Самостійно: 4 год

## 🎯 Мета уроку

Зрозуміти, що таке побічні ефекти (side effects) і як `useEffect` синхронізує компонент із «зовнішнім світом»: таймерами, подіями браузера та сервером. Навчитися коректно завантажувати дані з API з типізованими станами завантаження й помилки.

**Після уроку студент зможе:**

- пояснити, що таке side effect і чому його не можна робити просто в тілі компонента;
- правильно обирати масив залежностей (без масиву, `[]`, `[a, b]`);
- писати функцію очищення (cleanup) для таймерів і підписок на події;
- завантажувати дані через `fetch` з типізованими станами `isLoading` / `error` / `data`;
- запобігати race conditions за допомогою прапорця `ignore` або `AbortController`;
- розпізнавати ситуації, коли `useEffect` **не потрібен**.

## 📋 Передумови

- Урок 07: `useState`, повторний рендер, функціональне оновлення.
- Урок 08: контрольовані поля, lifting state up, похідні значення.
- Модуль 1, уроки 15–16: Promises, `async/await`, `fetch`, `try/catch`.
- Урок 03: narrowing (`instanceof`), union-типи.

## ⏱ План заняття (для викладача)

| Час | Етап | Що робимо |
|---|---|---|
| 0:00–0:10 | Розминка | Питання: «Як змінити заголовок вкладки браузера з React-компонента?» |
| 0:10–0:35 | Теорія 1 | Side effects, синтаксис `useEffect`, масив залежностей, cleanup, StrictMode |
| 0:35–0:55 | Практика 1 | Годинник із `setInterval` і трекер розміру вікна |
| 0:55–1:05 | Перерва | — |
| 1:05–1:25 | Теорія 2 | Fetching із типізованими станами, race conditions, «You Might Not Need an Effect» |
| 1:25–1:50 | Практика 2–3 | Список користувачів з API; пошук з `AbortController` |
| 1:50–2:00 | Підсумки | Типові помилки, питання, пояснення ДЗ |

## 📖 Теорія

### 1. Що таке side effect

Компонент React має бути схожим на **чисту функцію**: отримав props і state → повернув JSX. Без сюрпризів.

**Побічний ефект (side effect)** — будь-яка дія, що виходить за межі «обчислити JSX»:

- запит на сервер (`fetch`);
- таймери (`setTimeout`, `setInterval`);
- підписка на події `window` / `document` (`resize`, `keydown`);
- зміна `document.title`, робота з `localStorage`;
- підключення до WebSocket, чату, сторонньої бібліотеки (карти, графіки).

**Аналогія:** рендер — це кухар, який готує страву за рецептом. Side effect — це «зателефонувати постачальнику» або «увімкнути витяжку». Робити це посеред нарізання салату щоразу, коли кухар перечитує рецепт, — погана ідея. `useEffect` каже React: «спершу покажи результат на екрані, а **потім** виконай цю дію».

```tsx
import { useEffect, useState } from 'react';

function CartBadge() {
  const [count, setCount] = useState(0);

  // ❌ Не робіть так: код у тілі компонента виконується під час КОЖНОГО рендеру,
  // ще до того, як React оновив екран
  // document.title = `Кошик (${count})`;

  // ✅ Ефект виконається ПІСЛЯ рендеру і оновлення DOM
  useEffect(() => {
    document.title = `Кошик (${count})`;
  }, [count]);

  return <button onClick={() => setCount((c) => c + 1)}>Додати товар ({count})</button>;
}
// Натискаємо 3 рази → заголовок вкладки: "Кошик (3)"
```

### 2. Синтаксис і масив залежностей

```tsx
useEffect(() => {
  // 1. Код ефекту
  return () => {
    // 2. (необов'язково) cleanup — прибирання за ефектом
  };
}, [/* 3. масив залежностей */]);
```

Масив залежностей визначає, **коли** ефект запускається повторно:

| Варіант | Коли виконується | Приклад використання |
|---|---|---|
| `useEffect(fn)` — без масиву | Після **кожного** рендеру | Рідко потрібно; часто — помилка |
| `useEffect(fn, [])` — порожній | Один раз після першого рендеру (mount) | Підписка на `resize`, одноразове завантаження |
| `useEffect(fn, [a, b])` | Після першого рендеру і щоразу, коли змінилось `a` або `b` | Завантажити дані, коли змінився `userId` |

```tsx
import { useEffect, useState } from 'react';

function EffectDemo() {
  const [count, setCount] = useState(0);
  const [text, setText] = useState('');

  useEffect(() => {
    console.log('A: після кожного рендеру');
  });

  useEffect(() => {
    console.log('B: лише при першому рендері');
  }, []);

  useEffect(() => {
    console.log('C: count змінився →', count);
  }, [count]);

  return (
    <>
      <button onClick={() => setCount((c) => c + 1)}>+1</button>
      <input value={text} onChange={(e) => setText(e.target.value)} />
    </>
  );
}
// Перший рендер:      A, B, C: count змінився → 0
// Клік на "+1":       A, C: count змінився → 1
// Ввели літеру в поле: A   (C не запускається — count не змінився)
```

**Правило:** у масив залежностей треба додати **всі** значення з компонента (props, state, функції, оголошені всередині компонента), які використовуються в ефекті. Не «ті, від яких я хочу перезапуск», а всі, що реально читаються. ESLint-правило `react-hooks/exhaustive-deps` (вже є в шаблоні Vite) підсвітить, якщо щось пропущено.

> ⚠️ Ніколи не «вимикайте» попередження `exhaustive-deps` коментарем, щоб позбутися його. Зазвичай це означає, що ефект написано неправильно.

> ⚠️ Залежності порівнюються через `Object.is`. Об'єкт чи масив, створений у тілі компонента (`const options = { page: 1 }`), — новий при кожному рендері, тому ефект із такою залежністю запускатиметься щоразу. Залежте від примітивів (`page`), а не від об'єктів.

### 3. Cleanup — прибираємо за собою

Деякі ефекти щось «вмикають»: таймер, підписку, з'єднання. Якщо їх не вимкнути, вони продовжать працювати навіть після того, як компонент зник з екрана, — це **витік пам'яті (memory leak)**.

Функція, яку повертає ефект, — це **cleanup**. React викликає її:

1. перед повторним запуском ефекту (коли змінилися залежності);
2. коли компонент видаляється з екрана (unmount).

**Аналогія:** ви вийшли з кімнати — вимкніть світло. Зайшли в іншу кімнату (змінилися залежності) — вимкніть світло в попередній і увімкніть у новій.

#### Таймер

```tsx
import { useEffect, useState } from 'react';

function Stopwatch() {
  const [seconds, setSeconds] = useState(0);

  useEffect(() => {
    const id = setInterval(() => {
      setSeconds((s) => s + 1); // функціональне оновлення — не потрібна залежність seconds
    }, 1000);

    return () => clearInterval(id); // cleanup: зупиняємо інтервал
  }, []);

  return <p>Минуло: {seconds} с</p>;
}
// 0 → 1 → 2 → 3 ... кожну секунду
```

> 💡 Якщо написати `setSeconds(seconds + 1)` з порожнім масивом, лічильник «застрягне» на 1: ефект запам'ятав `seconds = 0` з першого рендеру (closure з уроку 13 модуля 1). Функціональне оновлення розв'язує проблему.

#### Підписка на події браузера

```tsx
import { useEffect, useState } from 'react';

function WindowSize() {
  const [width, setWidth] = useState(window.innerWidth);

  useEffect(() => {
    const handleResize = () => setWidth(window.innerWidth);

    window.addEventListener('resize', handleResize);
    return () => window.removeEventListener('resize', handleResize); // та сама функція!
  }, []);

  return <p>Ширина вікна: {width}px {width < 768 ? '📱' : '🖥'}</p>;
}
```

> ⚠️ `removeEventListener` спрацює лише з **тим самим** посиланням на функцію, що й `addEventListener`. Тому обробник оголошуємо як змінну всередині ефекту.

#### Ефект із залежністю і cleanup

```tsx
import { useEffect } from 'react';

type ChatRoomProps = { roomId: string };

function ChatRoom({ roomId }: ChatRoomProps) {
  useEffect(() => {
    console.log(`✅ Підключаємось до кімнати "${roomId}"`);
    return () => console.log(`❌ Відключаємось від "${roomId}"`);
  }, [roomId]);

  return <h2>Кімната: {roomId}</h2>;
}
// roomId: "general" → ✅ Підключаємось до кімнати "general"
// roomId змінився на "random":
//   ❌ Відключаємось від "general"
//   ✅ Підключаємось до кімнати "random"
```

### 4. StrictMode: чому ефект виконується двічі

У `main.tsx` шаблону Vite застосунок обгорнуто в `<StrictMode>`. У **режимі розробки** React навмисно робить для кожного компонента: mount → unmount → mount. Тому ви побачите в консолі:

```
✅ Підключаємось до кімнати "general"
❌ Відключаємось від "general"
✅ Підключаємось до кімнати "general"
```

Це не баг, а **перевірка**: якщо ваш cleanup написано правильно, користувач нічого не помітить. Якщо ж без cleanup з'являються два інтервали чи дві підписки — StrictMode щойно знайшов вам помилку.

> ⚠️ Не прибирайте `<StrictMode>`, щоб «виправити» подвійний запуск. Виправте cleanup. У production-збірці (`npm run build`) подвійного запуску немає.

### 5. Завантаження даних з типізованими станами

Будь-який запит до сервера має три стани: **завантаження**, **помилка**, **успіх**. Користувач повинен бачити кожен із них.

```tsx
import { useEffect, useState } from 'react';

type User = {
  id: number;
  name: string;
  email: string;
};

export function UserList() {
  const [users, setUsers] = useState<User[]>([]);
  const [isLoading, setIsLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    // Функцію-ефект НЕ можна робити async, тому оголошуємо async-функцію всередині
    async function loadUsers() {
      try {
        const res = await fetch('https://jsonplaceholder.typicode.com/users');
        if (!res.ok) {
          // fetch не кидає помилку на 404/500 — перевіряємо самі
          throw new Error(`Помилка сервера: ${res.status}`);
        }
        const data: User[] = await res.json();
        setUsers(data);
      } catch (err) {
        // err має тип unknown — звужуємо (narrowing)
        setError(err instanceof Error ? err.message : 'Невідома помилка');
      } finally {
        setIsLoading(false);
      }
    }

    loadUsers();
  }, []);

  if (isLoading) return <p>Завантаження...</p>;
  if (error) return <p role="alert">😢 {error}</p>;

  return (
    <ul>
      {users.map((u) => (
        <li key={u.id}>
          {u.name} — {u.email}
        </li>
      ))}
    </ul>
  );
}
// Спочатку "Завантаження...", потім список з 10 користувачів:
// Leanne Graham — Sincere@april.biz ...
```

> ⚠️ `useEffect(async () => {...})` — помилка: async-функція повертає Promise, а React очікує від ефекту або нічого, або cleanup-функцію.

> 💡 `const data: User[] = await res.json()` — ми **довіряємо**, що сервер повернув саме такі дані. TypeScript не перевіряє відповідь під час виконання. У реальних проєктах для цього використовують бібліотеки валідації (наприклад, Zod).

Альтернатива трьом окремим станам — один стан з discriminated union (урок 02). Так неможлива ситуація «і помилка, і дані одночасно»:

```tsx
type FetchState<T> =
  | { status: 'loading' }
  | { status: 'error'; error: string }
  | { status: 'success'; data: T };

const [state, setState] = useState<FetchState<User[]>>({ status: 'loading' });

// у JSX:
if (state.status === 'loading') return <p>Завантаження...</p>;
if (state.status === 'error') return <p>{state.error}</p>;
return <p>Користувачів: {state.data.length}</p>; // тут TS знає, що data існує
```

### 6. Race conditions — «гонка» запитів

Уявіть сторінку профілю, де `userId` змінюється кліками. Користувач швидко клікнув «1», потім «2». Запит для `1` виявився повільнішим і прийшов **після** запиту для `2`. Результат: на екрані дані користувача 1, хоча обрано 2. Це **race condition**.

```
клік userId=1 ──── запит 1 ───────────────────────► відповідь 1 (пізно!) → setUser(1) ❌
клік userId=2 ──────── запит 2 ──────► відповідь 2 → setUser(2)
```

**Рішення 1: прапорець `ignore`.** Cleanup попереднього ефекту позначає «цей результат уже не актуальний».

```tsx
import { useEffect, useState } from 'react';

type Post = { id: number; title: string; body: string };

function PostDetails({ postId }: { postId: number }) {
  const [post, setPost] = useState<Post | null>(null);

  useEffect(() => {
    let ignore = false;

    async function load() {
      const res = await fetch(`https://jsonplaceholder.typicode.com/posts/${postId}`);
      const data: Post = await res.json();
      if (!ignore) setPost(data); // ставимо дані лише якщо ефект ще актуальний
    }

    load();
    return () => {
      ignore = true; // postId змінився або компонент зник — ігноруємо стару відповідь
    };
  }, [postId]);

  return post ? <h2>{post.title}</h2> : <p>Завантаження...</p>;
}
```

**Рішення 2: `AbortController`.** Не лише ігнорує, а й **скасовує** сам HTTP-запит — економить трафік.

```tsx
import { useEffect, useState } from 'react';

type User = { id: number; firstName: string; lastName: string };
type SearchResponse = { users: User[] }; // DummyJSON повертає { users: [...] }

function UserSearch({ query }: { query: string }) {
  const [results, setResults] = useState<User[]>([]);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const controller = new AbortController();

    async function search() {
      try {
        const res = await fetch(
          `https://dummyjson.com/users/search?q=${encodeURIComponent(query)}`,
          { signal: controller.signal }, // прив'язуємо запит до контролера
        );
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        const data: SearchResponse = await res.json();
        setResults(data.users);
        setError(null);
      } catch (err) {
        // скасування — це не помилка для користувача
        if (err instanceof DOMException && err.name === 'AbortError') return;
        setError(err instanceof Error ? err.message : 'Невідома помилка');
      }
    }

    search();
    return () => controller.abort(); // скасовуємо попередній запит
  }, [query]);

  if (error) return <p>{error}</p>;
  return (
    <ul>
      {results.map((u) => (
        <li key={u.id}>{u.firstName} {u.lastName}</li>
      ))}
    </ul>
  );
}
```

У вкладці **Network** DevTools скасовані запити позначаються як `(canceled)`.

> 💡 У реальних проєктах для запитів часто використовують бібліотеки TanStack Query або SWR — вони беруть на себе кешування, повтори й race conditions. Але щоб розуміти, що вони роблять «під капотом», треба вміти написати це вручну.

### 7. You Might Not Need an Effect

Найчастіша помилка початківців — використовувати `useEffect` там, де він не потрібен. Ефект — це «аварійний вихід» для синхронізації із **зовнішніми** системами. Якщо зовнішньої системи немає — ефект, швидше за все, зайвий.

**Випадок 1: обчислення з props/state** → обчислюйте під час рендеру.

```tsx
// ❌ Зайвий стан + зайвий ефект + зайвий рендер
const [fullName, setFullName] = useState('');
useEffect(() => {
  setFullName(`${firstName} ${lastName}`);
}, [firstName, lastName]);

// ✅ Просто змінна
const fullName = `${firstName} ${lastName}`;
```

**Випадок 2: реакція на дію користувача** → код в обробнику події.

```tsx
// ❌ Відправляємо замовлення "через ефект"
const [submitted, setSubmitted] = useState(false);
useEffect(() => {
  if (submitted) {
    fetch('/api/order', { method: 'POST' });
  }
}, [submitted]);

// ✅ Користувач натиснув кнопку — це подія, а не синхронізація
const handleOrder = async () => {
  await fetch('/api/order', { method: 'POST' });
  showToast('Замовлення оформлено');
};
```

**Випадок 3: скинути стан при зміні props** → використайте `key`.

```tsx
// ❌ useEffect(() => setComment(''), [userId]);
// ✅ React створить новий екземпляр компонента з чистим станом
<CommentForm key={userId} userId={userId} />
```

Шпаргалка:

| Задача | Потрібен `useEffect`? |
|---|---|
| Відфільтрувати/порахувати дані з state | ❌ Обчислити під час рендеру |
| Відправити форму, додати в кошик | ❌ Обробник події |
| Скинути стан форми при зміні `id` | ❌ `key` |
| Завантажити дані, коли відкрилась сторінка / змінився `id` | ✅ |
| Таймер, підписка на `resize`, WebSocket | ✅ + cleanup |
| Синхронізувати `document.title`, сторонній віджет | ✅ |

## 🛠 Практика в класі

### Завдання 1. Годинник, який можна сховати (20 хв)

Створіть компонент `Clock`, що показує поточний час (`new Date().toLocaleTimeString('uk-UA')`) і оновлюється щосекунди. Додайте до `App` кнопку «Показати/сховати годинник». Переконайтеся в консолі, що після приховування інтервал зупиняється (додайте `console.log('tick')` в інтервал).

Бонус: компонент `WindowSize` з теорії, але також показує висоту.

<details>
<summary>Рішення</summary>

```tsx
import { useEffect, useState } from 'react';

function Clock() {
  const [time, setTime] = useState(() => new Date());

  useEffect(() => {
    const id = setInterval(() => {
      console.log('tick');
      setTime(new Date());
    }, 1000);
    return () => clearInterval(id);
  }, []);

  return <p>🕒 {time.toLocaleTimeString('uk-UA')}</p>;
}

export default function App() {
  const [isVisible, setIsVisible] = useState(true);

  return (
    <div>
      <button onClick={() => setIsVisible((v) => !v)}>
        {isVisible ? 'Сховати' : 'Показати'} годинник
      </button>
      {isVisible && <Clock />}
    </div>
  );
}
// Після "Сховати" повідомлення 'tick' у консолі припиняються.
```

</details>

### Завдання 2. Каталог користувачів з API (15 хв)

Завантажте список з `https://jsonplaceholder.typicode.com/users` і покажіть картки: ім'я, email, місто (`address.city`). Обов'язково: типи `User` і `Address`, стани завантаження і помилки. Перевірте помилку: змініть URL на неіснуючий (`/userss`) — має з'явитися повідомлення «Помилка сервера: 404».

<details>
<summary>Рішення</summary>

```tsx
import { useEffect, useState } from 'react';

type Address = { city: string; street: string };
type User = { id: number; name: string; email: string; address: Address };

export function UserCards() {
  const [users, setUsers] = useState<User[]>([]);
  const [isLoading, setIsLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    let ignore = false;

    async function load() {
      try {
        const res = await fetch('https://jsonplaceholder.typicode.com/users');
        if (!res.ok) throw new Error(`Помилка сервера: ${res.status}`);
        const data: User[] = await res.json();
        if (!ignore) setUsers(data);
      } catch (err) {
        if (!ignore) setError(err instanceof Error ? err.message : 'Невідома помилка');
      } finally {
        if (!ignore) setIsLoading(false);
      }
    }

    load();
    return () => {
      ignore = true;
    };
  }, []);

  if (isLoading) return <p>Завантаження...</p>;
  if (error) return <p role="alert">{error}</p>;

  return (
    <div className="cards">
      {users.map((u) => (
        <article key={u.id} className="card">
          <h3>{u.name}</h3>
          <p>📧 {u.email}</p>
          <p>📍 {u.address.city}</p>
        </article>
      ))}
    </div>
  );
}
```

</details>

### Завдання 3. Перегляд постів без race condition (20 хв)

Створіть `PostViewer`: кнопки «Пост 1» … «Пост 5» змінюють `postId`; компонент завантажує `https://jsonplaceholder.typicode.com/posts/{postId}` і показує заголовок і текст. Використайте `AbortController`. У DevTools → Network увімкніть throttling «Slow 4G», швидко поклацайте кнопки й переконайтеся, що старі запити мають статус `(canceled)`, а на екрані — завжди останній обраний пост.

<details>
<summary>Рішення</summary>

```tsx
import { useEffect, useState } from 'react';

type Post = { id: number; title: string; body: string };

export function PostViewer() {
  const [postId, setPostId] = useState(1);
  const [post, setPost] = useState<Post | null>(null);
  const [isLoading, setIsLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const controller = new AbortController();

    async function load() {
      setIsLoading(true);
      setError(null);
      try {
        const res = await fetch(`https://jsonplaceholder.typicode.com/posts/${postId}`, {
          signal: controller.signal,
        });
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        const data: Post = await res.json();
        setPost(data);
        setIsLoading(false);
      } catch (err) {
        if (err instanceof DOMException && err.name === 'AbortError') return;
        setError(err instanceof Error ? err.message : 'Невідома помилка');
        setIsLoading(false);
      }
    }

    load();
    return () => controller.abort();
  }, [postId]);

  return (
    <div>
      {[1, 2, 3, 4, 5].map((id) => (
        <button key={id} onClick={() => setPostId(id)} disabled={id === postId}>
          Пост {id}
        </button>
      ))}
      {isLoading && <p>Завантаження...</p>}
      {error && <p role="alert">{error}</p>}
      {post && !isLoading && (
        <article>
          <h2>{post.title}</h2>
          <p>{post.body}</p>
        </article>
      )}
    </div>
  );
}
```

</details>

## ❌ Типові помилки початківців

| Помилка | Чому це проблема | Як правильно |
|---|---|---|
| `useEffect(async () => ...)` | Ефект повертає Promise замість cleanup | Оголосити async-функцію всередині і викликати її |
| Немає масиву залежностей + `setState` в ефекті | Нескінченний цикл: рендер → ефект → setState → рендер... | Додати правильний масив залежностей |
| Пропущена залежність | Ефект бачить «застарілі» значення (stale closure) | Додати всі використані значення; слухати ESLint |
| Немає cleanup для `setInterval` / `addEventListener` | Витік пам'яті, подвійні таймери | Повертати `() => clearInterval(id)` / `removeEventListener` |
| Не перевіряють `res.ok` | 404/500 потрапляють у «успішні» дані | `if (!res.ok) throw new Error(...)` |
| `catch (err)` і одразу `err.message` | `err` має тип `unknown` | `err instanceof Error ? err.message : '...'` |
| Немає стану завантаження/помилки | Користувач бачить порожній екран | Показувати всі три стани |
| Прибирають `StrictMode` через подвійний лог | Ховають справжній баг | Писати коректний cleanup |
| Похідні дані через `useEffect` + `setState` | Зайвий рендер, складніший код | Обчислювати під час рендеру |
| Об'єкт/масив із тіла компонента в залежностях | Ефект запускається на кожному рендері | Залежати від примітивів |

## 🏠 Домашнє завдання (~4 год)

Створіть репозиторій `react-effects-practice` (Vite + `react-ts`). Кожне завдання — окремий компонент і окремий commit. Надішліть посилання на репозиторій.

1. **Базовий — «Таймер зворотного відліку» (45 хв).** Поле для введення кількості секунд, кнопки «Старт», «Пауза», «Скинути». Відлік через `setInterval` у `useEffect`, що залежить від прапорця `isRunning`. На нулі — зупинка й повідомлення «Час вийшов! ⏰», а також `document.title` показує залишок часу. Обов'язковий cleanup.

2. **Середній — «Погода» (1 год 15 хв).** Використайте безкоштовний API без ключа [Open-Meteo](https://open-meteo.com/en/docs): `https://api.open-meteo.com/v1/forecast?latitude=50.45&longitude=30.52&current=temperature_2m,wind_speed_10m`. Select із 4 містами (Київ, Львів, Одеса, Харків — координати зберігайте в масиві об'єктів). При зміні міста — новий запит з `AbortController`. Типізуйте відповідь (`WeatherResponse`), покажіть стани завантаження та помилки.

3. **Середній — «Гарячі клавіші» (45 хв).** Компонент-галерея з 5 картинок (`https://picsum.photos/id/{n}/400/300`). Перемикання стрілками `←` / `→` через підписку на `keydown` у `window` з cleanup. Кнопка «Вимкнути клавіатуру» прибирає компонент-слухача, і клавіші перестають працювати.

4. **⭐ Просунутий — «Пошук книг» (1 год 15 хв).** Пошук через `https://openlibrary.org/search.json?q={query}&limit=10`. Поле пошуку контрольоване; запит відправляється лише якщо введено ≥ 3 символи і через 500 мс після останнього натискання (debounce через `setTimeout` + `clearTimeout` у cleanup). Скасовуйте попередні запити через `AbortController`. Стан — discriminated union `FetchState<Book[]>` (`idle` | `loading` | `error` | `success`). Показуйте назву, автора і рік першої публікації.

**Критерії оцінювання (100 балів):**

- [ ] 20 — усі таймери й підписки мають cleanup; у StrictMode немає подвійних ефектів
- [ ] 20 — масиви залежностей правильні, немає попереджень `exhaustive-deps`
- [ ] 20 — завантаження даних з обробкою `res.ok`, loading та error станами
- [ ] 15 — дані API типізовані, немає `any`, `catch` коректно звужує `unknown`
- [ ] 15 — race conditions розв'язані (`ignore` або `AbortController`)
- [ ] 5 — немає зайвих ефектів для похідних даних
- [ ] 5 — репозиторій на GitHub, по commit-у на завдання

## ❓ Питання для самоперевірки

1. Що таке side effect? Наведіть 3 приклади.
2. Коли виконується ефект без масиву залежностей, з `[]` і з `[userId]`?
3. Коли React викликає функцію cleanup?
4. Чому в режимі розробки ефект запускається двічі? Що з цим робити?
5. Чому не можна передати в `useEffect` async-функцію напряму?
6. Чому треба перевіряти `res.ok` після `fetch`?
7. Що таке race condition при завантаженні даних? Назвіть два способи боротьби.
8. Чим `AbortController` кращий за прапорець `ignore`?
9. Як правильно порахувати `fullName` з `firstName` і `lastName`? Чи потрібен тут ефект?
10. Користувач натиснув «Купити» — потрібно відправити POST-запит. Де має бути цей код?

<details>
<summary>Відповіді (для викладача)</summary>

1. Дія, що виходить за межі обчислення JSX і взаємодіє із зовнішнім світом: `fetch`, `setInterval`, `addEventListener` на `window`, зміна `document.title`, `localStorage`.
2. Без масиву — після кожного рендеру; `[]` — лише після першого рендеру (mount); `[userId]` — після першого рендеру і щоразу, коли змінився `userId`.
3. Перед повторним запуском ефекту (змінилися залежності) і при видаленні компонента (unmount).
4. `StrictMode` у dev-режимі робить mount → unmount → mount, щоб виявити відсутній або неправильний cleanup. Треба написати правильний cleanup, а не вимикати StrictMode.
5. Async-функція завжди повертає Promise, а React чекає від ефекту `undefined` або функцію cleanup.
6. `fetch` відхиляє Promise лише при мережевій помилці; відповіді 404/500 вважаються «успішними», тому статус треба перевіряти вручну.
7. Ситуація, коли відповідь на старий запит приходить пізніше за новий і перезаписує актуальні дані. Рішення: прапорець `ignore` у cleanup або `AbortController` + `controller.abort()` у cleanup.
8. `AbortController` реально скасовує HTTP-запит (економить мережу й ресурси), а `ignore` лише ігнорує результат.
9. `const fullName = \`${firstName} ${lastName}\`` прямо в тілі компонента; ефект не потрібен.
10. В обробнику події (`handleBuy`), бо це реакція на конкретну дію користувача, а не синхронізація із зовнішньою системою.

</details>

## 📚 Корисні ресурси

- [react.dev — Synchronizing with Effects](https://react.dev/learn/synchronizing-with-effects)
- [react.dev — You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect)
- [react.dev — Lifecycle of Reactive Effects](https://react.dev/learn/lifecycle-of-reactive-effects)
- [react.dev — useEffect (reference)](https://react.dev/reference/react/useEffect)
- [react.dev — StrictMode](https://react.dev/reference/react/StrictMode)
- [MDN — AbortController](https://developer.mozilla.org/en-US/docs/Web/API/AbortController)
- [MDN — Using the Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)
- [JSONPlaceholder — тестовий REST API](https://jsonplaceholder.typicode.com/)
- [DummyJSON — тестовий API з пошуком](https://dummyjson.com/docs)

**Наступний урок:** [10-useref.md](10-useref.md) — useRef: DOM та mutable значення
