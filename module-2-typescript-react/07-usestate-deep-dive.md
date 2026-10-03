# Урок 07. useState Deep Dive та обробка подій

> **Модуль 2. TypeScript та Основи React** · Аудиторно: 2 год · Самостійно: 4 год

## 🎯 Мета уроку

Зробити інтерфейс «живим»: зрозуміти, як React зберігає дані компонента між рендерами (state), як працює перерендер, і навчитися правильно оновлювати стан — особливо об'єкти та масиви — у відповідь на дії користувача.

**Після уроку студент зможе:**

- пояснити різницю між state і props та коли потрібен state;
- використовувати `useState` з виведеними та явними типами (`useState<User | null>(null)`);
- обробляти події `onClick`, `onChange` з правильною типізацією;
- пояснити механіку перерендеру, batching і «state як знімок» (snapshot);
- використовувати functional updates (`setCount((c) => c + 1)`);
- іммутабельно оновлювати об'єкти та масиви і не зберігати в state те, що можна обчислити (derived state).

## 📋 Передумови

- Уроки 05–06: JSX, компоненти, типізовані props, списки з `key`.
- Урок 03: discriminated unions, function types; урок 04: generics (`useState<T>` — це generic).
- Spread-оператор, `map`/`filter` (Модуль 1, уроки 07–08), closures (урок 13).

## ⏱ План заняття (для викладача)

| Час | Етап | Що робимо |
|---|---|---|
| 0:00–0:10 | Розминка | Перевірка ДЗ; демо: лічильник на `let count` — «чому не працює?» |
| 0:10–0:30 | Теорія + live coding | State vs props, `useState`, типізація стану, правила hooks |
| 0:30–0:45 | Теорія + live coding | Події: `onClick`, `onChange`, типи подій, передача аргументів |
| 0:45–1:05 | Теорія | Механіка рендеру, state як snapshot, functional updates, batching |
| 1:05–1:20 | Live coding | Іммутабельні оновлення об'єктів і масивів, derived state |
| 1:20–1:55 | Практика в класі | Завдання 1–3 |
| 1:55–2:00 | Підсумок | Питання, ДЗ |

## 📖 Теорія

### Чому звичайна змінна не працює

```tsx
function Counter() {
  let count = 0;

  function handleClick() {
    count = count + 1;
    console.log(count); // 1, 2, 3... у консолі змінюється
  }

  return <button onClick={handleClick}>Натиснуто: {count}</button>; // на екрані завжди 0 😢
}
```

Дві проблеми:

1. **Зміна локальної змінної не запускає рендер** — React не знає, що щось змінилося.
2. **Навіть якби запустила** — при наступному виклику функції `Counter` рядок `let count = 0` знову обнулить значення.

Потрібна «пам'ять» компонента, яка переживе повторні виклики і повідомить React про зміну. Це — **state**.

### State vs props

| | Props | State |
|---|---|---|
| Звідки | Передає батьківський компонент | Належить самому компоненту |
| Хто змінює | Лише батько | Сам компонент через setter |
| Аналогія | Налаштування, з якими вас «створили» | Ваша власна пам'ять / нотатник |
| Приклад | `title`, `price` товару | Кількість у кошику, текст у полі пошуку, чи відкрите меню |

> 💡 **Аналогія.** Props — як інструкція, яку дав керівник (ви її не змінюєте). State — як ваш особистий блокнот: записуєте туди, що змінилося, і інші бачать результат.

### `useState`

```tsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);
  //     ↑ поточне значення  ↑ функція-setter    ↑ початкове значення

  return (
    <button onClick={() => setCount(count + 1)}>
      Натиснуто: {count}
    </button>
  );
}
```

- `useState(0)` повертає **tuple** з двох елементів (пам'ятаєте урок 01?): поточне значення і функцію для його зміни.
- Назви довільні, але домовленість: `[something, setSomething]`.
- Виклик `setCount(...)` **зберігає нове значення і просить React перерендерити** компонент.
- Початкове значення використовується **лише під час першого рендеру**.

Кожен екземпляр компонента має **власний** state:

```tsx
function App() {
  return (
    <>
      <Counter /> {/* свій count */}
      <Counter /> {/* інший, незалежний count */}
    </>
  );
}
```

#### Правила hooks

Функції, що починаються з `use` (`useState`, `useEffect`, ...), — це **hooks**. Головні правила:

1. Викликати hooks **лише на верхньому рівні** компонента — не в `if`, циклах чи вкладених функціях.
2. Викликати hooks **лише в компонентах** (або в custom hooks — урок 11).

```tsx
function Profile({ isAdmin }: { isAdmin: boolean }) {
  // ❌ Не можна: hook в умові
  // if (isAdmin) { const [x, setX] = useState(0); }

  // ✅ Hook завжди викликається, умова — нижче
  const [showPanel, setShowPanel] = useState(false);
  return isAdmin ? <button onClick={() => setShowPanel(!showPanel)}>Панель</button> : null;
}
```

React розрізняє state-змінні за **порядком викликів** hooks, тому порядок має бути однаковим при кожному рендері.

### Типізація стану

`useState` — generic-функція (урок 04): `useState<T>(initial)`. Зазвичай TS **виводить** тип з початкового значення:

```tsx
const [count, setCount] = useState(0);          // number
const [query, setQuery] = useState("");         // string
const [isOpen, setIsOpen] = useState(false);    // boolean

setCount("5");
// ❌ Error: Argument of type 'string' is not assignable to parameter of type 'SetStateAction<number>'.
```

Явний тип потрібен, коли з початкового значення тип **не зрозумілий**:

```tsx
interface User {
  id: number;
  name: string;
  email: string;
}

// Користувач ще не завантажений → null
const [user, setUser] = useState<User | null>(null);

// Порожній масив — без типу TS виведе never[]
const [todos, setTodos] = useState<Todo[]>([]);

// Literal union — без типу виведеться string
type Tab = "profile" | "orders" | "settings";
const [activeTab, setActiveTab] = useState<Tab>("profile");
```

А для складного стану — discriminated union з уроку 03:

```tsx
type LoadState =
  | { status: "idle" }
  | { status: "loading" }
  | { status: "success"; data: User[] }
  | { status: "error"; message: string };

const [state, setState] = useState<LoadState>({ status: "idle" });
// setState({ status: "loading" });
// setState({ status: "success", data: users });
```

Завантаження даних з API зі станом ми зробимо в уроці 09 (`useEffect`).

> 💡 Якщо обчислення початкового значення «дороге» (наприклад, читання й парсинг `localStorage`), передайте **функцію**: `useState(() => loadFromStorage())`. React викличе її лише один раз, а не на кожному рендері.

### Обробка подій

У JSX обробник передається як **функція** в prop `onClick`, `onChange`, `onSubmit` тощо:

```tsx
function LikeButton() {
  const [likes, setLikes] = useState(0);

  function handleClick() {
    setLikes(likes + 1);
  }

  return <button onClick={handleClick}>❤️ {likes}</button>;
}
```

> ⚠️ **Передавайте функцію, а не викликайте її!** `onClick={handleClick}` — ✅. `onClick={handleClick()}` — ❌ функція виконається під час рендеру, а setter у ній запустить новий рендер → нескінченний цикл (*Too many re-renders*).

Передача аргументів — через стрілочну функцію:

```tsx
function SizePicker() {
  const [size, setSize] = useState<"S" | "M" | "L">("M");
  const sizes = ["S", "M", "L"] as const;

  return (
    <div>
      {sizes.map((s) => (
        <button
          key={s}
          className={s === size ? "active" : ""}
          onClick={() => setSize(s)}   // ✅ стрілка викличе setSize лише при кліку
        >
          {s}
        </button>
      ))}
      <p>Обраний розмір: {size}</p>
    </div>
  );
}
```

Домовленість щодо назв: функції-обробники — `handleSomething` (`handleClick`, `handleDelete`), props-обробники — `onSomething` (`onClick`, `onDelete`).

#### Типізація подій

Якщо обробник написаний **inline**, TS сам виводить тип події:

```tsx
<input onChange={(e) => setQuery(e.target.value)} />
// e: ChangeEvent<HTMLInputElement> — виведено автоматично
```

Якщо обробник — **окрема функція**, тип події треба вказати. Типи імпортуємо з `react`:

```tsx
import { useState } from "react";
import type { ChangeEvent, MouseEvent } from "react";

function SearchBox() {
  const [query, setQuery] = useState("");
  const [onlyInStock, setOnlyInStock] = useState(false);

  function handleQueryChange(e: ChangeEvent<HTMLInputElement>) {
    setQuery(e.target.value);              // value — завжди рядок
  }

  function handleStockChange(e: ChangeEvent<HTMLInputElement>) {
    setOnlyInStock(e.target.checked);      // для checkbox — checked
  }

  function handleClear(e: MouseEvent<HTMLButtonElement>) {
    console.log("Клік у точці", e.clientX, e.clientY);
    setQuery("");
  }

  return (
    <div>
      <input value={query} onChange={handleQueryChange} placeholder="Пошук товару" />
      <label>
        <input type="checkbox" checked={onlyInStock} onChange={handleStockChange} />
        Лише в наявності
      </label>
      <button onClick={handleClear}>Очистити</button>
      <p>Шукаємо: «{query}» {onlyInStock && "(в наявності)"}</p>
    </div>
  );
}
```

| Подія | Тип | Елемент |
|---|---|---|
| `onClick` | `MouseEvent<HTMLButtonElement>` | кнопка |
| `onChange` (input) | `ChangeEvent<HTMLInputElement>` | `<input>` |
| `onChange` (select) | `ChangeEvent<HTMLSelectElement>` | `<select>` |
| `onChange` (textarea) | `ChangeEvent<HTMLTextAreaElement>` | `<textarea>` |
| `onKeyDown` | `KeyboardEvent<HTMLInputElement>` | поле вводу |
| `onSubmit` | `FormEvent<HTMLFormElement>` | форма (урок 08) |

> 💡 Не пам'ятаєте тип? Напишіть обробник inline, наведіть курсор на `e` у VS Code — побачите точний тип, і скопіюйте його.

> ⚠️ Імпортований `MouseEvent` з `react` — це не те саме, що глобальний DOM-тип `MouseEvent`. Для React-обробників завжди імпортуйте типи з `react`.

Поле `<input value={query} onChange={...} />` — це **контрольований компонент**: значення поля завжди береться зі state. Форми, валідацію і передачу даних між компонентами детально розберемо в уроці 08.

### Як працює рендер

Коли ви викликаєте setter, відбувається три кроки:

```
1. Trigger  — setCount(1): React запам'ятовує нове значення і ставить рендер у чергу
2. Render   — React знову викликає функцію-компонент Counter(); useState(0) тепер повертає 1
3. Commit   — React порівнює новий JSX зі старим і змінює в DOM лише різницю
```

> 💡 **Аналогія.** Ресторан: ви робите замовлення (trigger), кухар готує страву за рецептом (render — виклик функції), офіціант ставить страву на стіл (commit — зміни в DOM).

Важливі наслідки:

- **Рендер = виклик вашої функції.** Весь код у тілі компонента виконується знову на кожному рендері.
- Перерендер компонента **перерендерює і всіх його дітей**.
- Якщо нове значення **таке саме** (`Object.is(old, new)`), React може пропустити рендер.

```tsx
function RenderLogger() {
  const [count, setCount] = useState(0);
  console.log("Рендер! count =", count); // виводиться при кожному рендері
  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

> ⚠️ У режимі розробки `<StrictMode>` викликає компонент **двічі**, тож лог з'явиться двічі. Це навмисно — так React допомагає знаходити «нечисті» компоненти. У продакшн-білді цього немає.

### State як знімок (snapshot)

Найважливіша і найменш очевидна ідея цього уроку. Значення state **всередині одного рендеру не змінюється**. Setter не змінює змінну `count` — він просить React зробити **новий** рендер з новим значенням.

```tsx
function Counter() {
  const [count, setCount] = useState(0);

  function handleClick() {
    setCount(count + 1); // setCount(0 + 1)
    setCount(count + 1); // setCount(0 + 1)
    setCount(count + 1); // setCount(0 + 1)
    console.log(count);  // 0 — у цьому рендері count завжди 0!
  }

  return <button onClick={handleClick}>{count}</button>; // після кліку: 1, а не 3
}
```

> 💡 **Аналогія.** State — як фотографія. Обробник події «бачить» фото, зроблене під час рендеру. Ви можете замовити нове фото (setter), але те, що у вас в руках, не зміниться.

Навіть через затримку обробник бачить «старе фото» (це closure з Модуля 1):

```tsx
function DelayedAlert() {
  const [count, setCount] = useState(0);

  function handleClick() {
    setCount(count + 5);
    setTimeout(() => {
      alert(count); // покаже 0, а не 5 — значення з моменту кліку
    }, 2000);
  }

  return <button onClick={handleClick}>+5 (зараз {count})</button>;
}
```

### Functional updates: `setCount((prev) => prev + 1)`

Якщо нове значення залежить від попереднього, передайте в setter **функцію-оновлювач** (updater). React викличе її з **актуальним** значенням:

```tsx
function handleClick() {
  setCount((c) => c + 1); // 0 → 1
  setCount((c) => c + 1); // 1 → 2
  setCount((c) => c + 1); // 2 → 3
}
// Після кліку: 3 ✅
```

| Запис | Що передаємо | Коли використовувати |
|---|---|---|
| `setCount(count + 1)` | Нове значення | Значення не залежить від попереднього, або оновлення одне |
| `setCount((c) => c + 1)` | Функцію «як отримати нове з попереднього» | Кілька оновлень поспіль, оновлення в `setTimeout`/після `await`, інкременти, toggle |

```tsx
setIsOpen((open) => !open);                    // toggle
setTodos((prev) => [...prev, newTodo]);        // додати в масив
```

> 💡 Назви параметра updater-а зазвичай — перша літера змінної (`c`), або `prev`. Updater має бути **чистою** функцією — без побічних ефектів усередині.

### Batching — групування оновлень

React **не** робить рендер після кожного виклику setter. Він збирає всі оновлення з одного обробника події і робить **один** рендер наприкінці. Це називається **batching**.

```tsx
function Checkout() {
  const [step, setStep] = useState(1);
  const [isPaid, setIsPaid] = useState(false);
  const [message, setMessage] = useState("");

  console.log("render");

  function handlePay() {
    setIsPaid(true);
    setStep(2);
    setMessage("Дякуємо за оплату!");
    // три оновлення → ОДИН рендер → "render" у консолі один раз
  }

  return (
    <div>
      <p>Крок {step}. {isPaid ? message : "Очікуємо оплату"}</p>
      <button onClick={handlePay} disabled={isPaid}>Оплатити</button>
    </div>
  );
}
```

> 💡 **Аналогія.** Офіціант не біжить на кухню після кожної страви, яку ви назвали, — він записує все замовлення і передає його одним разом.

Починаючи з React 18, batching працює **всюди**: в обробниках подій, у `setTimeout`, після `await` у промісах.

### Іммутабельні оновлення об'єктів

State треба вважати **read-only**. Не змінюйте об'єкт — створіть **новий**.

```tsx
interface Profile {
  name: string;
  city: string;
  notifications: { email: boolean; push: boolean };
}

function ProfileEditor() {
  const [profile, setProfile] = useState<Profile>({
    name: "Олена",
    city: "Київ",
    notifications: { email: true, push: false },
  });

  function handleCityChange() {
    // ❌ Мутація: об'єкт той самий (те саме посилання) → React не бачить змін
    // profile.city = "Львів";
    // setProfile(profile);

    // ✅ Новий об'єкт: копіюємо всі поля через spread і перезаписуємо одне
    setProfile({ ...profile, city: "Львів" });
  }

  function togglePush() {
    // Вкладений об'єкт теж копіюємо!
    setProfile((prev) => ({
      ...prev,
      notifications: { ...prev.notifications, push: !prev.notifications.push },
    }));
  }

  return (
    <div>
      <p>{profile.name}, {profile.city}</p>
      <p>Push: {profile.notifications.push ? "увімкнено" : "вимкнено"}</p>
      <button onClick={handleCityChange}>Переїхати до Львова</button>
      <button onClick={togglePush}>Перемкнути push</button>
    </div>
  );
}
```

Чому так: React порівнює старе і нове значення через `Object.is` — тобто **за посиланням**. Змінений «на місці» об'єкт — це той самий об'єкт, тож React вважає, що нічого не сталося.

Оновлення поля за назвою (зручно для форм — знадобиться в уроці 08):

```tsx
function updateField(field: keyof Profile, value: string) {
  setProfile((prev) => ({ ...prev, [field]: value })); // computed property name
}
```

### Іммутабельні оновлення масивів

| Дія | ❌ Мутує масив | ✅ Повертає новий масив |
|---|---|---|
| Додати | `push`, `unshift` | `[...arr, item]`, `[item, ...arr]` |
| Видалити | `splice`, `pop`, `shift` | `filter` |
| Змінити елемент | `arr[i] = x` | `map` |
| Відсортувати / розвернути | `sort`, `reverse` | `toSorted`, `toReversed` (ES2023) або `[...arr].sort()` |
| Вставити в позицію | `splice` | `[...arr.slice(0, i), item, ...arr.slice(i)]` або `toSpliced` |

```tsx
interface Todo {
  id: string;
  title: string;
  done: boolean;
}

function TodoApp() {
  const [todos, setTodos] = useState<Todo[]>([
    { id: "t1", title: "Вивчити useState", done: false },
    { id: "t2", title: "Зробити ДЗ", done: false },
  ]);
  const [newTitle, setNewTitle] = useState("");

  function addTodo() {
    const title = newTitle.trim();
    if (!title) return;
    const todo: Todo = { id: crypto.randomUUID(), title, done: false };
    setTodos((prev) => [...prev, todo]);       // додати
    setNewTitle("");
  }

  function toggleTodo(id: string) {
    setTodos((prev) =>
      prev.map((t) => (t.id === id ? { ...t, done: !t.done } : t)), // змінити один
    );
  }

  function deleteTodo(id: string) {
    setTodos((prev) => prev.filter((t) => t.id !== id));            // видалити
  }

  function sortByTitle() {
    setTodos((prev) => prev.toSorted((a, b) => a.title.localeCompare(b.title, "uk")));
  }

  return (
    <div>
      <input value={newTitle} onChange={(e) => setNewTitle(e.target.value)} placeholder="Нова задача" />
      <button onClick={addTodo}>Додати</button>
      <button onClick={sortByTitle}>Сортувати А–Я</button>
      <ul>
        {todos.map((t) => (
          <li key={t.id}>
            <label>
              <input type="checkbox" checked={t.done} onChange={() => toggleTodo(t.id)} />
              <span style={{ textDecoration: t.done ? "line-through" : "none" }}>{t.title}</span>
            </label>
            <button onClick={() => deleteTodo(t.id)}>✕</button>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

> 💡 `crypto.randomUUID()` генерує унікальний `id` **один раз при створенні** задачі — це нормально. Генерувати `key` під час рендеру — ні (урок 06).

> ⚠️ Зверніть увагу на `{ ...t, done: !t.done }` усередині `map`: навіть при зміні одного елемента масиву створюємо **новий об'єкт** для цього елемента. `t.done = !t.done` — це мутація.

### Коли state НЕ потрібен: derived state

Не все, що змінюється на екрані, має бути в state. Якщо значення можна **обчислити** з props або іншого state — обчислюйте його під час рендеру.

```tsx
// ❌ Погано: дублювання — totalPrice і itemsCount треба вручну синхронізувати
const [items, setItems] = useState<CartItem[]>([]);
const [totalPrice, setTotalPrice] = useState(0);   // зайвий state!
const [itemsCount, setItemsCount] = useState(0);    // зайвий state!

// ✅ Добре: одне джерело правди, решта — обчислюється
const [items, setItems] = useState<CartItem[]>([]);
const totalPrice = items.reduce((sum, i) => sum + i.price * i.qty, 0);
const itemsCount = items.reduce((sum, i) => sum + i.qty, 0);
```

Чек-лист «чи потрібен тут state?»:

| Питання | Якщо «так» → |
|---|---|
| Значення приходить через props? | Не state — використовуйте props |
| Значення не змінюється з часом? | Не state — звичайна константа |
| Можна обчислити з інших props/state? | Не state — обчисліть під час рендеру |
| Значення змінюється, але не впливає на те, що на екрані (таймер-id, лічильник кліків для аналітики)? | Не state — `useRef` (урок 10) |
| Змінюється з часом і впливає на UI? | ✅ State |

Ще одна типова помилка — копіювати props у state:

```tsx
// ❌ Якщо батько передасть новий name, state цього не помітить
function Greeting({ name }: { name: string }) {
  const [userName] = useState(name);
  return <h1>Привіт, {userName}</h1>;
}

// ✅ Просто використовуйте prop
function GreetingGood({ name }: { name: string }) {
  return <h1>Привіт, {name}</h1>;
}
```

Також краще зберігати **id** обраного елемента, а не копію об'єкта:

```tsx
const [selectedId, setSelectedId] = useState<string | null>(null);
const selectedTodo = todos.find((t) => t.id === selectedId); // derived — завжди актуальний
```

## 🛠 Практика в класі

### Завдання 1. Лічильник з кроком

Компонент `StepCounter`: значення лічильника, поле вводу «крок» (число), кнопки «+крок», «−крок», «+3 рази по кроку» (три виклики setter-а поспіль — має додати `3 × крок`), «Скинути». Лічильник не може бути менше 0. Якщо значення > 10 — показати «🔥 Гаряче!».

<details><summary>Рішення</summary>

```tsx
import { useState } from "react";

export function StepCounter() {
  const [count, setCount] = useState(0);
  const [step, setStep] = useState(1);

  function add(delta: number) {
    setCount((c) => Math.max(0, c + delta)); // functional update + обмеження
  }

  function addThreeTimes() {
    add(step);
    add(step);
    add(step); // працює, бо кожен виклик отримує актуальне c
  }

  return (
    <div>
      <h2>{count} {count > 10 && "🔥 Гаряче!"}</h2>
      <label>
        Крок:{" "}
        <input
          type="number"
          min={1}
          value={step}
          onChange={(e) => setStep(Number(e.target.value) || 1)}
        />
      </label>
      <div>
        <button onClick={() => add(step)}>+{step}</button>
        <button onClick={() => add(-step)}>−{step}</button>
        <button onClick={addThreeTimes}>+{step} × 3</button>
        <button onClick={() => setCount(0)}>Скинути</button>
      </div>
    </div>
  );
}
```

</details>

### Завдання 2. Список задач

На основі `TodoApp` з теорії додайте:

1. Лічильник «Виконано X з Y» — як **derived state** (без додаткового `useState`).
2. Фільтр: кнопки «Всі / Активні / Виконані» — state з типом `type Filter = "all" | "active" | "done"`.
3. Кнопку «Видалити виконані».
4. Додавання задачі натисканням Enter у полі (`onKeyDown`, перевірка `e.key === "Enter"`).

<details><summary>Рішення</summary>

```tsx
import { useState } from "react";
import type { KeyboardEvent } from "react";

interface Todo {
  id: string;
  title: string;
  done: boolean;
}

type Filter = "all" | "active" | "done";

const FILTER_LABELS: Record<Filter, string> = { all: "Всі", active: "Активні", done: "Виконані" };
const FILTERS: Filter[] = ["all", "active", "done"];

export function TodoApp() {
  const [todos, setTodos] = useState<Todo[]>([]);
  const [newTitle, setNewTitle] = useState("");
  const [filter, setFilter] = useState<Filter>("all");

  // derived state
  const doneCount = todos.filter((t) => t.done).length;
  const visibleTodos = todos.filter((t) =>
    filter === "all" ? true : filter === "done" ? t.done : !t.done,
  );

  function addTodo() {
    const title = newTitle.trim();
    if (!title) return;
    setTodos((prev) => [...prev, { id: crypto.randomUUID(), title, done: false }]);
    setNewTitle("");
  }

  function handleKeyDown(e: KeyboardEvent<HTMLInputElement>) {
    if (e.key === "Enter") addTodo();
  }

  function toggleTodo(id: string) {
    setTodos((prev) => prev.map((t) => (t.id === id ? { ...t, done: !t.done } : t)));
  }

  function clearDone() {
    setTodos((prev) => prev.filter((t) => !t.done));
  }

  return (
    <div>
      <input
        value={newTitle}
        onChange={(e) => setNewTitle(e.target.value)}
        onKeyDown={handleKeyDown}
        placeholder="Що потрібно зробити?"
      />
      <button onClick={addTodo}>Додати</button>

      <p>Виконано {doneCount} з {todos.length}</p>

      <div>
        {FILTERS.map((f) => (
          <button key={f} onClick={() => setFilter(f)} disabled={f === filter}>
            {FILTER_LABELS[f]}
          </button>
        ))}
        <button onClick={clearDone} disabled={doneCount === 0}>Видалити виконані</button>
      </div>

      <ul>
        {visibleTodos.map((t) => (
          <li key={t.id}>
            <label>
              <input type="checkbox" checked={t.done} onChange={() => toggleTodo(t.id)} />
              {t.title}
            </label>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

</details>

### Завдання 3. Кошик

Дано масив товарів. Зробіть компонент `Cart`, де state — масив `CartItem` (`id`, `title`, `price`, `qty`). Для кожного товару — кнопки «−» / «+» (при `qty` = 1 кнопка «−» видаляє товар з кошика) і «Видалити». Внизу — загальна кількість товарів і сума (derived). Порожній кошик — «Кошик порожній 🛒».

```tsx
const initialCart: CartItem[] = [
  { id: "p1", title: "Навушники", price: 1299, qty: 1 },
  { id: "p2", title: "Чохол", price: 299, qty: 2 },
  { id: "p3", title: "Павербанк", price: 899, qty: 1 },
];
```

<details><summary>Рішення</summary>

```tsx
import { useState } from "react";

interface CartItem {
  id: string;
  title: string;
  price: number;
  qty: number;
}

const initialCart: CartItem[] = [
  { id: "p1", title: "Навушники", price: 1299, qty: 1 },
  { id: "p2", title: "Чохол", price: 299, qty: 2 },
  { id: "p3", title: "Павербанк", price: 899, qty: 1 },
];

export function Cart() {
  const [items, setItems] = useState<CartItem[]>(initialCart);

  const totalQty = items.reduce((sum, i) => sum + i.qty, 0);
  const totalPrice = items.reduce((sum, i) => sum + i.price * i.qty, 0);

  function changeQty(id: string, delta: number) {
    setItems((prev) =>
      prev
        .map((i) => (i.id === id ? { ...i, qty: i.qty + delta } : i))
        .filter((i) => i.qty > 0), // qty 0 → видаляємо
    );
  }

  function removeItem(id: string) {
    setItems((prev) => prev.filter((i) => i.id !== id));
  }

  if (items.length === 0) {
    return <p>Кошик порожній 🛒</p>;
  }

  return (
    <div>
      <ul>
        {items.map((i) => (
          <li key={i.id}>
            {i.title} — {i.price} грн ×{" "}
            <button onClick={() => changeQty(i.id, -1)}>−</button>
            {i.qty}
            <button onClick={() => changeQty(i.id, 1)}>+</button>{" "}
            = {i.price * i.qty} грн
            <button onClick={() => removeItem(i.id)}>Видалити</button>
          </li>
        ))}
      </ul>
      <p>Товарів: {totalQty}. Разом: <strong>{totalPrice} грн</strong></p>
    </div>
  );
}
```

</details>

## ❌ Типові помилки початківців

| Помилка | Чому | Як правильно |
|---|---|---|
| `onClick={handleClick()}` | Функція викликається під час рендеру → *Too many re-renders* | `onClick={handleClick}` або `onClick={() => handleClick(id)}` |
| Очікують нове значення одразу після `setCount` | State — знімок, нове значення буде в наступному рендері | Використати обчислене значення в змінній або дочекатися рендеру |
| `setCount(count + 1)` тричі поспіль | Усі три бачать той самий `count` | `setCount((c) => c + 1)` |
| `profile.city = "Львів"; setProfile(profile)` | Мутація, те саме посилання — React не бачить змін | `setProfile({ ...profile, city: "Львів" })` |
| `todos.push(t); setTodos(todos)` | Мутація масиву | `setTodos((prev) => [...prev, t])` |
| Поверхнева копія вкладеного об'єкта | Вкладений об'єкт залишається тим самим | Копіювати кожен рівень: `{ ...p, address: { ...p.address, city } }` |
| `useState([])` без типу | TS виводить `never[]` | `useState<Todo[]>([])` |
| `useState(null)` для об'єкта | Тип `null`, неможливо записати користувача | `useState<User \| null>(null)` |
| Зберігають у state суму, кількість, відфільтрований список | Дублювання, розсинхронізація | Derived state — обчислювати під час рендеру |
| Hook всередині `if` чи циклу | Порушує порядок hooks | Hooks — лише на верхньому рівні компонента |
| Копіюють props у state | State не оновиться, коли зміниться prop | Використовувати prop напряму |

## 🏠 Домашнє завдання (~4 год)

Створіть новий репозиторій `react-state-practice` (Vite + React + TS). Кожне завдання — окремий компонент у `src/components/`, усі показані в `App`. Здача — Pull Request з гілки `homework-07` у `main` з описом і GIF/скріншотами роботи.

### 1. Базовий — «Перемикачі» (≈45 хв)

Компонент `SettingsPanel`: перемикач теми (`"light" | "dark"`, змінює клас обгортки), чекбокси «Email-сповіщення» і «Push-сповіщення» (один state-об'єкт `settings` з іммутабельним оновленням), кнопка «Скинути налаштування». Обробники — окремі функції з типізованими подіями.

### 2. Базовий — «Акордеон FAQ» (≈45 хв)

Компонент `Faq` з масивом з 5 питань (дані через props). Клік на питання відкриває відповідь; одночасно відкрита лише одна відповідь (зберігайте `openId: string | null`, а не boolean у кожному елементі). Повторний клік закриває.

### 3. Середній — «Список покупок» (≈1.5 год)

Компонент `ShoppingList`: додавання товару (назва + кількість) через поле вводу та Enter/кнопку, позначення «куплено», редагування кількості (+/−), видалення, сортування за назвою (`toSorted`), фільтр «Всі / Потрібно купити / Куплено». Лічильники «Всього / Куплено» — derived state. Порожній стан для кожного фільтра.

### 4. ⭐ Просунутий — «Квіз» (≈1 год)

Компонент `Quiz` з 5 питань (варіанти відповідей). Стан опишіть як discriminated union: `{ status: "playing"; questionIndex: number; score: number } | { status: "finished"; score: number }`. Після відповіді — підсвітка правильної/неправильної (окремий state `selectedOption`), кнопка «Далі». В кінці — результат і «Пройти ще раз». У описі PR поясніть, які значення ви свідомо **не** зберігали в state і чому.

### Критерії оцінювання

| Критерій | Бали |
|---|:---:|
| Здача через PR, структура компонентів, `npm run build` без помилок, немає `any` | 10 |
| Правильна типізація `useState` (явні типи для `null`, масивів, literal unions) | 15 |
| Типізовані обробники подій, жодних `onClick={fn()}` | 10 |
| Іммутабельні оновлення об'єктів і масивів (без `push`, `splice`, прямих присвоєнь) | 25 |
| Functional updates там, де нове значення залежить від попереднього | 10 |
| Derived state замість дублювання (лічильники, фільтри, обраний елемент) | 20 |
| Завдання 4: discriminated union у state, пояснення в PR | 10 |
| **Разом** | **100** |

## ❓ Питання для самоперевірки

1. Чим state відрізняється від props?
2. Чому зміна звичайної змінної `let` не оновлює UI?
3. Що повертає `useState` і коли використовується початкове значення?
4. Коли потрібно явно вказувати тип у `useState<...>`? Наведіть 3 приклади.
5. Опишіть три етапи оновлення UI після виклику setter-а.
6. Що виведе на екран лічильник після кліку, якщо в обробнику тричі викликано `setCount(count + 1)`? А `setCount((c) => c + 1)`?
7. Що таке batching?
8. Чому не можна змінити об'єкт у state напряму (`user.name = "..."`) і викликати `setUser(user)`?
9. Як іммутабельно додати, видалити і змінити елемент масиву в state?
10. Що таке derived state? Наведіть приклад значення, яке не варто зберігати в state.

<details><summary>Відповіді (для викладача)</summary>

1. Props передає батько, компонент їх лише читає; state належить компоненту, змінюється через setter і викликає перерендер.
2. Зміна змінної не повідомляє React про потребу рендеру, а при наступному виклику функції компонента змінна ініціалізується заново.
3. Tuple `[значення, setter]`. Початкове значення використовується лише під час першого рендеру.
4. Коли тип не виводиться з початкового значення: `useState<User | null>(null)`, `useState<Todo[]>([])`, `useState<"light" | "dark">("light")`, стан-discriminated union.
5. Trigger (setter ставить оновлення в чергу) → Render (React знову викликає функцію компонента) → Commit (React застосовує різницю до DOM).
6. `1` — бо `count` у цьому рендері — знімок зі значенням 0; з functional update — `3`, бо кожен updater отримує актуальне значення.
7. React групує кілька оновлень state з одного обробника (а з React 18 — і з таймерів/промісів) і робить один рендер.
8. Об'єкт залишається тим самим посиланням; React порівнює через `Object.is` і вважає, що нічого не змінилося; крім того, мутація ламає «знімки» попередніх рендерів.
9. Додати: `[...prev, item]`; видалити: `prev.filter((x) => x.id !== id)`; змінити: `prev.map((x) => x.id === id ? { ...x, done: true } : x)`.
10. Значення, яке обчислюється з наявних props/state під час рендеру: загальна сума кошика, кількість виконаних задач, відфільтрований список, обраний об'єкт за `selectedId`.

</details>

## 📚 Корисні ресурси

- [react.dev — State: A Component's Memory](https://react.dev/learn/state-a-components-memory)
- [react.dev — Responding to Events](https://react.dev/learn/responding-to-events)
- [react.dev — Render and Commit](https://react.dev/learn/render-and-commit)
- [react.dev — State as a Snapshot](https://react.dev/learn/state-as-a-snapshot)
- [react.dev — Queueing a Series of State Updates](https://react.dev/learn/queueing-a-series-of-state-updates)
- [react.dev — Updating Objects in State](https://react.dev/learn/updating-objects-in-state)
- [react.dev — Updating Arrays in State](https://react.dev/learn/updating-arrays-in-state)
- [react.dev — Choosing the State Structure](https://react.dev/learn/choosing-the-state-structure)
- [react.dev — useState (reference)](https://react.dev/reference/react/useState)
- [React TypeScript Cheatsheet — Forms and Events](https://react-typescript-cheatsheet.netlify.app/docs/basic/getting-started/forms_and_events)

**Наступний урок:** [08-forms-lifting-state.md](08-forms-lifting-state.md) — Форми, контрольовані компоненти, lifting state up
