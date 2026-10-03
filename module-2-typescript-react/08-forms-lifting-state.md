# Урок 08. Форми, контрольовані компоненти, lifting state up

> **Модуль 2. TypeScript та Основи React** · Аудиторно: 2 год · Самостійно: 4 год

## 🎯 Мета уроку

Навчитися будувати форми в React «правильним» способом — через контрольовані компоненти з типізованими подіями, а також зрозуміти, де має жити стан, коли ним користуються кілька компонентів.

**Після уроку студент зможе:**

- створювати контрольовані `input`, `textarea`, `select` і `checkbox`, пов'язані зі станом;
- типізувати обробники подій через `ChangeEvent` та `FormEvent`;
- зберігати кілька полів форми в одному об'єкті стану й оновлювати їх одним обробником;
- додавати просту валідацію та показувати повідомлення про помилки;
- піднімати стан (lifting state up) до спільного батьківського компонента й передавати його через props;
- пояснити принцип «єдиного джерела правди» (single source of truth).

## 📋 Передумови

- Урок 06: компоненти, props, списки та `key`.
- Урок 07: `useState`, функціональне оновлення стану (`setX(prev => ...)`), обробка подій `onClick`.
- Уроки 02 і 04: `type`/`interface`, union-типи, `keyof`, `Partial`, `Record`.
- Готовий Vite-проєкт із шаблоном `react-ts` (`npm create vite@latest`).

## ⏱ План заняття (для викладача)

| Час | Етап | Що робимо |
|---|---|---|
| 0:00–0:10 | Розминка | Згадуємо `useState` та події; питання: «як React дізнається, що користувач щось ввів?» |
| 0:10–0:35 | Теорія 1 | Контрольовані компоненти, `ChangeEvent`, `FormEvent`, `preventDefault` |
| 0:35–0:55 | Практика 1 | Форма зворотного зв'язку з кількома полями в одному об'єкті |
| 0:55–1:05 | Перерва | — |
| 1:05–1:20 | Теорія 2 | Валідація, lifting state up, single source of truth |
| 1:20–1:50 | Практика 2–3 | Валідація реєстрації; Todo-додаток із піднятим станом |
| 1:50–2:00 | Підсумки | Типові помилки, питання для самоперевірки, пояснення ДЗ |

## 📖 Теорія

### 1. Контрольований компонент: React — «головний»

У звичайному HTML поле `<input>` саме пам'ятає, що в нього ввели. У React ми зазвичай робимо інакше: значення поля зберігається у **стані** компонента, а input лише показує його.

**Аналогія:** табло на стадіоні. Табло (input) не вирішує, який рахунок показувати, — воно показує те, що йому сказав суддя (state). Коли забивають гол (користувач натискає клавішу), суддя оновлює рахунок, і табло показує нове значення.

Такий input називають **контрольованим (controlled)**: його значення повністю контролює React.

```tsx
import { useState } from 'react';

function NameInput() {
  const [name, setName] = useState('');

  return (
    <div>
      <input
        value={name}                              // 1. значення береться зі стану
        onChange={(e) => setName(e.target.value)} // 2. кожна зміна оновлює стан
        placeholder="Ваше ім'я"
      />
      <p>Привіт, {name || 'незнайомцю'}!</p>
    </div>
  );
}
// Вводимо "Оля" → під полем одразу з'являється "Привіт, Оля!"
```

Цикл завжди однаковий: **користувач вводить → `onChange` → `setState` → повторний рендер → input показує нове значення.**

> ⚠️ Якщо вказати `value`, але забути `onChange`, поле стане «замороженим» — ввести нічого не вийде, а React покаже попередження в консолі. Для поля лише для читання додайте `readOnly`.

**Неконтрольований (uncontrolled)** input — це коли браузер сам зберігає значення, а ми читаємо його лише в потрібний момент (наприклад, через `ref` — це урок 10). Для більшості форм у React використовують контрольовані компоненти: так легко валідувати, форматувати й показувати значення в інших місцях.

### 2. Типізація подій: `ChangeEvent` і `FormEvent`

Коли обробник написаний прямо в JSX (`onChange={(e) => ...}`), TypeScript сам виводить тип `e`. Але щойно ми виносимо обробник в окрему функцію, тип треба вказати явно.

```tsx
import { useState } from 'react';
import type { ChangeEvent, FormEvent } from 'react';

function SearchForm() {
  const [query, setQuery] = useState('');

  // ChangeEvent<HTMLInputElement> — подія зміни саме input-а
  const handleChange = (e: ChangeEvent<HTMLInputElement>) => {
    setQuery(e.target.value); // e.target має тип HTMLInputElement → є .value
  };

  // FormEvent<HTMLFormElement> — подія відправки форми
  const handleSubmit = (e: FormEvent<HTMLFormElement>) => {
    e.preventDefault(); // забороняємо браузеру перезавантажувати сторінку
    console.log('Шукаємо:', query);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input value={query} onChange={handleChange} />
      <button type="submit">Знайти</button>
    </form>
  );
}
// Вводимо "react", натискаємо Enter або кнопку → у консолі: Шукаємо: react
```

> 💡 У шаблоні Vite увімкнено `verbatimModuleSyntax`, тому типи імпортуємо через `import type { ... }`. Альтернатива — писати `React.ChangeEvent<...>` після `import React from 'react'`, але сучасний стиль — іменовані імпорти.

Шпаргалка типів подій:

| Елемент / подія | Тип параметра |
|---|---|
| `<input onChange>` | `ChangeEvent<HTMLInputElement>` |
| `<textarea onChange>` | `ChangeEvent<HTMLTextAreaElement>` |
| `<select onChange>` | `ChangeEvent<HTMLSelectElement>` |
| `<form onSubmit>` | `FormEvent<HTMLFormElement>` |
| `<button onClick>` | `MouseEvent<HTMLButtonElement>` (з `'react'`, не глобальний!) |
| `<input onKeyDown>` | `KeyboardEvent<HTMLInputElement>` |

> 💡 Не пам'ятаєте тип? Наведіть курсор на `onChange` у VS Code — підказка покаже точний тип обробника.

> ⚠️ `MouseEvent`, `KeyboardEvent` існують і як глобальні типи браузера. Для React-обробників імпортуйте їх із `'react'`, інакше отримаєте помилку несумісності типів.

### 3. Різні типи полів

```tsx
import { useState } from 'react';

type Size = 'S' | 'M' | 'L';

function OrderOptions() {
  const [comment, setComment] = useState('');
  const [size, setSize] = useState<Size>('M');
  const [giftWrap, setGiftWrap] = useState(false);

  return (
    <div>
      {/* textarea у React теж має value, а не дочірній текст */}
      <textarea value={comment} onChange={(e) => setComment(e.target.value)} />

      {/* select: value на самому <select>, а не selected на <option> */}
      <select value={size} onChange={(e) => setSize(e.target.value as Size)}>
        <option value="S">S</option>
        <option value="M">M</option>
        <option value="L">L</option>
      </select>

      {/* checkbox: використовуємо checked і e.target.checked */}
      <label>
        <input
          type="checkbox"
          checked={giftWrap}
          onChange={(e) => setGiftWrap(e.target.checked)}
        />
        Подарункова упаковка
      </label>

      <p>Розмір: {size}, упаковка: {giftWrap ? 'так' : 'ні'}</p>
    </div>
  );
}
```

> ⚠️ `e.target.value` завжди **рядок**, навіть у `<input type="number">`. Для чисел перетворюйте явно: `Number(e.target.value)` або `e.target.valueAsNumber`.

`as Size` тут — це твердження типу: ми знаємо, що в `<select>` є лише опції `S`, `M`, `L`, тому рядок точно належить до `Size`.

### 4. Кілька полів в одному об'єкті стану

Якщо в формі 5–10 полів, заводити 10 `useState` незручно. Зберігаємо все в одному об'єкті й використовуємо атрибут `name`, який збігається з ключем об'єкта.

```tsx
import { useState } from 'react';
import type { ChangeEvent, FormEvent } from 'react';

type ProfileForm = {
  firstName: string;
  email: string;
  city: string;
  bio: string;
};

const initialForm: ProfileForm = { firstName: '', email: '', city: 'Київ', bio: '' };

function ProfileEditor() {
  const [form, setForm] = useState<ProfileForm>(initialForm);

  // Один обробник для input, select і textarea
  const handleChange = (
    e: ChangeEvent<HTMLInputElement | HTMLSelectElement | HTMLTextAreaElement>,
  ) => {
    const { name, value } = e.target;
    // [name] — обчислюване ім'я ключа: firstName, email, city або bio
    setForm((prev) => ({ ...prev, [name]: value }));
  };

  const handleSubmit = (e: FormEvent<HTMLFormElement>) => {
    e.preventDefault();
    console.log(form);
    setForm(initialForm); // очищаємо форму
  };

  return (
    <form onSubmit={handleSubmit}>
      <input name="firstName" value={form.firstName} onChange={handleChange} />
      <input name="email" type="email" value={form.email} onChange={handleChange} />
      <select name="city" value={form.city} onChange={handleChange}>
        <option>Київ</option>
        <option>Львів</option>
        <option>Одеса</option>
      </select>
      <textarea name="bio" value={form.bio} onChange={handleChange} />
      <button type="submit">Зберегти</button>
    </form>
  );
}
// Після відправки в консолі:
// { firstName: 'Оля', email: 'olia@mail.com', city: 'Львів', bio: 'Люблю React' }
```

Ключові моменти:

1. `name` у полі **має точно збігатися** з ключем у типі `ProfileForm`.
2. `...prev` копіює старі поля, а `[name]: value` перезаписує лише одне — стан не мутуємо (як у уроці 07).
3. Функціональне оновлення `prev => ...` гарантує, що ми працюємо з актуальним станом.

> 💡 Для `<option>` без атрибута `value` значенням стає його текст. Тому `<option>Київ</option>` дає значення `'Київ'`.

### 5. Проста валідація

Валідація — перевірка, чи коректні дані, **перед** тим як їх відправити. Помилки теж зручно тримати в об'єкті, де ключі — назви полів.

```tsx
type SignUpForm = { email: string; password: string; confirm: string };

// Partial<Record<...>> — об'єкт, де будь-яке поле може мати текст помилки (або бути відсутнім)
type FormErrors = Partial<Record<keyof SignUpForm, string>>;

function validate(values: SignUpForm): FormErrors {
  const errors: FormErrors = {};

  if (!values.email.includes('@')) {
    errors.email = 'Введіть коректний email';
  }
  if (values.password.length < 8) {
    errors.password = 'Пароль має містити щонайменше 8 символів';
  }
  if (values.confirm !== values.password) {
    errors.confirm = 'Паролі не збігаються';
  }
  return errors;
}

console.log(validate({ email: 'olia', password: '123', confirm: '1' }));
// { email: 'Введіть коректний email',
//   password: 'Пароль має містити щонайменше 8 символів',
//   confirm: 'Паролі не збігаються' }
console.log(Object.keys(validate({ email: 'a@b.ua', password: '12345678', confirm: '12345678' })).length);
// 0 → помилок немає
```

У компоненті викликаємо `validate` під час відправки:

```tsx
const handleSubmit = (e: FormEvent<HTMLFormElement>) => {
  e.preventDefault();
  const newErrors = validate(form);
  setErrors(newErrors);
  if (Object.keys(newErrors).length === 0) {
    alert('Реєстрація успішна!');
  }
};

// у JSX під полем:
{errors.email && <p className="error">{errors.email}</p>}
```

> 💡 Це «валідація при відправці». Можна валідувати і при кожній зміні — тоді помилки краще не зберігати в стані, а **обчислювати** під час рендеру: `const errors = validate(form);`. Детальніше про похідні значення — нижче.

> 💡 Не забувайте і про вбудовану HTML-валідацію: `required`, `type="email"`, `minLength`. Вона працює і в React, але повідомлення браузера складно стилізувати, тому в реальних проєктах часто роблять свою.

### 6. Lifting state up — піднімаємо стан угору

Уявіть інтернет-магазин: компонент `SearchBar` має поле пошуку, а компонент `ProductList` — показує товари. Як `ProductList` дізнається, що ввели в `SearchBar`? Вони «брати», і напряму обмінюватися даними не можуть: у React дані йдуть **лише згори вниз** через props.

**Рішення:** перенести стан у їхнього найближчого спільного батька. Батько зберігає `query` і передає:

- `SearchBar` — значення і функцію для зміни (`query`, `onQueryChange`);
- `ProductList` — лише значення для фільтрації.

**Аналогія:** двоє дітей ділять один пульт від телевізора. Щоб не сваритися, пульт тримає мама (батьківський компонент), а діти просять її перемкнути канал (викликають callback).

```tsx
import { useState } from 'react';

type Product = { id: number; title: string; price: number };

const products: Product[] = [
  { id: 1, title: 'Ноутбук', price: 32000 },
  { id: 2, title: 'Навушники', price: 2500 },
  { id: 3, title: 'Ноутбучна сумка', price: 1200 },
];

type SearchBarProps = {
  query: string;
  onQueryChange: (value: string) => void; // callback-проп
};

function SearchBar({ query, onQueryChange }: SearchBarProps) {
  return (
    <input
      value={query}
      onChange={(e) => onQueryChange(e.target.value)}
      placeholder="Пошук товару..."
    />
  );
}

type ProductListProps = { items: Product[] };

function ProductList({ items }: ProductListProps) {
  if (items.length === 0) return <p>Нічого не знайдено</p>;
  return (
    <ul>
      {items.map((p) => (
        <li key={p.id}>
          {p.title} — {p.price} грн
        </li>
      ))}
    </ul>
  );
}

export function Shop() {
  // стан живе в спільному батькові
  const [query, setQuery] = useState('');

  // похідне значення — обчислюємо, а не зберігаємо в окремому стані
  const visible = products.filter((p) =>
    p.title.toLowerCase().includes(query.toLowerCase()),
  );

  return (
    <div>
      <SearchBar query={query} onQueryChange={setQuery} />
      <ProductList items={visible} />
    </div>
  );
}
// Вводимо "ноут" → у списку: "Ноутбук — 32000 грн", "Ноутбучна сумка — 1200 грн"
```

Схема потоку даних:

```
            Shop  (state: query)
           /                    \
  query, onQueryChange        items (відфільтровані)
         ↓                          ↓
     SearchBar                 ProductList
         │
   onQueryChange("ноут") ──► setQuery у Shop ──► новий рендер обох дітей
```

> 💡 Назви callback-пропсів за домовленістю починаються з `on`: `onChange`, `onAdd`, `onDelete`, `onQueryChange`. А функції-обробники всередині компонента — з `handle`: `handleSubmit`, `handleClick`.

### 7. Single source of truth — єдине джерело правди

Кожен шматок даних повинен **зберігатися в одному місці**. Якщо одне й те саме значення лежить у двох станах, рано чи пізно вони розсинхронізуються.

```tsx
// ❌ Погано: visible дублює інформацію, яку можна обчислити з todos і filter
const [todos, setTodos] = useState<Todo[]>([]);
const [filter, setFilter] = useState<'all' | 'done'>('all');
const [visible, setVisible] = useState<Todo[]>([]); // треба вручну оновлювати щоразу!

// ✅ Добре: зберігаємо мінімум, решту обчислюємо під час рендеру
const [todos, setTodos] = useState<Todo[]>([]);
const [filter, setFilter] = useState<'all' | 'done'>('all');
const visible = filter === 'all' ? todos : todos.filter((t) => t.done);
const doneCount = todos.filter((t) => t.done).length;
```

Правило-питання перед кожним `useState`: **«Чи можу я обчислити це з наявних props або state?»** Якщо так — це не стан, а похідне значення (derived value).

| Чи це стан? | Приклад |
|---|---|
| ✅ Так: змінюється з часом і не обчислюється | текст у полі, список задач, обраний фільтр |
| ❌ Ні: приходить через props | `items` у `ProductList` |
| ❌ Ні: обчислюється з іншого стану | відфільтрований список, кількість виконаних, сума кошика |

> 💡 У React 19 з'явилися **Actions**: можна передати функцію в `<form action={...}>` і працювати з `FormData`. Це зручно для серверних форм, але основа, яку питають на співбесідах, — контрольовані компоненти й `onSubmit`. У курсі використовуємо саме їх.

## 🛠 Практика в класі

### Завдання 1. Форма зворотного зв'язку (20 хв)

Створіть компонент `FeedbackForm` з полями: ім'я (`name`), email (`email`), тема (`topic`: select з варіантами «Питання», «Скарга», «Пропозиція») та повідомлення (`message`: textarea). Усі поля — в одному об'єкті стану. Під формою покажіть «живий» попередній перегляд: `Від: Оля (olia@mail.com), тема: Питання`. При відправці виведіть об'єкт у консоль і очистіть форму.

Стартовий код:

```tsx
import { useState } from 'react';
import type { ChangeEvent, FormEvent } from 'react';

type Feedback = {
  name: string;
  email: string;
  topic: string;
  message: string;
};

const emptyFeedback: Feedback = { name: '', email: '', topic: 'Питання', message: '' };

export function FeedbackForm() {
  // TODO: стан форми
  // TODO: handleChange для всіх полів
  // TODO: handleSubmit
  return <form>{/* TODO */}</form>;
}
```

**Очікуваний результат:** поля редагуються, прев'ю оновлюється з кожною літерою, після «Надіслати» в консолі об'єкт, а поля порожні.

<details>
<summary>Рішення</summary>

```tsx
import { useState } from 'react';
import type { ChangeEvent, FormEvent } from 'react';

type Feedback = {
  name: string;
  email: string;
  topic: string;
  message: string;
};

const emptyFeedback: Feedback = { name: '', email: '', topic: 'Питання', message: '' };

export function FeedbackForm() {
  const [form, setForm] = useState<Feedback>(emptyFeedback);

  const handleChange = (
    e: ChangeEvent<HTMLInputElement | HTMLSelectElement | HTMLTextAreaElement>,
  ) => {
    const { name, value } = e.target;
    setForm((prev) => ({ ...prev, [name]: value }));
  };

  const handleSubmit = (e: FormEvent<HTMLFormElement>) => {
    e.preventDefault();
    console.log('Відправлено:', form);
    setForm(emptyFeedback);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input name="name" value={form.name} onChange={handleChange} placeholder="Ім'я" />
      <input name="email" type="email" value={form.email} onChange={handleChange} placeholder="Email" />
      <select name="topic" value={form.topic} onChange={handleChange}>
        <option>Питання</option>
        <option>Скарга</option>
        <option>Пропозиція</option>
      </select>
      <textarea name="message" value={form.message} onChange={handleChange} />
      <button type="submit">Надіслати</button>

      <p>
        Від: {form.name || '—'} ({form.email || '—'}), тема: {form.topic}
      </p>
    </form>
  );
}
```

</details>

### Завдання 2. Реєстрація з валідацією (15 хв)

Створіть `SignUpForm` з полями `email`, `password`, `confirm` і чекбоксом `agree` («Погоджуюсь з правилами»). Правила:

- email містить `@`;
- пароль — від 8 символів;
- `confirm` збігається з паролем;
- `agree` має бути `true`.

Помилки показуйте під полями після спроби відправки. Якщо помилок немає — показати текст «Акаунт створено ✅» замість форми.

<details>
<summary>Рішення</summary>

```tsx
import { useState } from 'react';
import type { ChangeEvent, FormEvent } from 'react';

type SignUp = { email: string; password: string; confirm: string; agree: boolean };
type SignUpErrors = Partial<Record<keyof SignUp, string>>;

const initial: SignUp = { email: '', password: '', confirm: '', agree: false };

function validate(v: SignUp): SignUpErrors {
  const errors: SignUpErrors = {};
  if (!v.email.includes('@')) errors.email = 'Некоректний email';
  if (v.password.length < 8) errors.password = 'Мінімум 8 символів';
  if (v.confirm !== v.password) errors.confirm = 'Паролі не збігаються';
  if (!v.agree) errors.agree = 'Потрібно погодитися з правилами';
  return errors;
}

export function SignUpForm() {
  const [form, setForm] = useState<SignUp>(initial);
  const [errors, setErrors] = useState<SignUpErrors>({});
  const [isDone, setIsDone] = useState(false);

  const handleChange = (e: ChangeEvent<HTMLInputElement>) => {
    const { name, value, type, checked } = e.target;
    // для чекбокса беремо checked, для решти — value
    setForm((prev) => ({ ...prev, [name]: type === 'checkbox' ? checked : value }));
  };

  const handleSubmit = (e: FormEvent<HTMLFormElement>) => {
    e.preventDefault();
    const newErrors = validate(form);
    setErrors(newErrors);
    if (Object.keys(newErrors).length === 0) setIsDone(true);
  };

  if (isDone) return <p>Акаунт створено ✅</p>;

  return (
    <form onSubmit={handleSubmit} noValidate>
      <input name="email" value={form.email} onChange={handleChange} placeholder="Email" />
      {errors.email && <p className="error">{errors.email}</p>}

      <input name="password" type="password" value={form.password} onChange={handleChange} placeholder="Пароль" />
      {errors.password && <p className="error">{errors.password}</p>}

      <input name="confirm" type="password" value={form.confirm} onChange={handleChange} placeholder="Повторіть пароль" />
      {errors.confirm && <p className="error">{errors.confirm}</p>}

      <label>
        <input name="agree" type="checkbox" checked={form.agree} onChange={handleChange} />
        Погоджуюсь з правилами
      </label>
      {errors.agree && <p className="error">{errors.agree}</p>}

      <button type="submit">Зареєструватися</button>
    </form>
  );
}
```

`noValidate` вимикає вбудовані підказки браузера, щоб показувалися лише наші повідомлення.

</details>

### Завдання 3. Todo з піднятим станом (25 хв)

Розбийте Todo-додаток на компоненти:

- `AddTodoForm` — власний стан лише для тексту в полі; при відправці викликає `onAdd(text)`;
- `TodoList` — отримує `todos`, `onToggle(id)`, `onDelete(id)`;
- `TodoApp` — зберігає масив `todos` (єдине джерело правди) і показує лічильник «Виконано: X з Y» (похідне значення!).

Порожні задачі (лише пробіли) не додавати.

```tsx
type Todo = { id: number; text: string; done: boolean };
```

<details>
<summary>Рішення</summary>

```tsx
import { useState } from 'react';
import type { FormEvent } from 'react';

type Todo = { id: number; text: string; done: boolean };

type AddTodoFormProps = { onAdd: (text: string) => void };

function AddTodoForm({ onAdd }: AddTodoFormProps) {
  // локальний стан: текст поля потрібен лише цьому компоненту
  const [text, setText] = useState('');

  const handleSubmit = (e: FormEvent<HTMLFormElement>) => {
    e.preventDefault();
    const trimmed = text.trim();
    if (!trimmed) return;
    onAdd(trimmed);
    setText('');
  };

  return (
    <form onSubmit={handleSubmit}>
      <input value={text} onChange={(e) => setText(e.target.value)} placeholder="Нова задача" />
      <button type="submit">Додати</button>
    </form>
  );
}

type TodoListProps = {
  todos: Todo[];
  onToggle: (id: number) => void;
  onDelete: (id: number) => void;
};

function TodoList({ todos, onToggle, onDelete }: TodoListProps) {
  return (
    <ul>
      {todos.map((todo) => (
        <li key={todo.id}>
          <label>
            <input type="checkbox" checked={todo.done} onChange={() => onToggle(todo.id)} />
            {todo.text}
          </label>
          <button onClick={() => onDelete(todo.id)}>✕</button>
        </li>
      ))}
    </ul>
  );
}

export function TodoApp() {
  const [todos, setTodos] = useState<Todo[]>([]);

  const addTodo = (text: string) =>
    setTodos((prev) => [...prev, { id: Date.now(), text, done: false }]);

  const toggleTodo = (id: number) =>
    setTodos((prev) => prev.map((t) => (t.id === id ? { ...t, done: !t.done } : t)));

  const deleteTodo = (id: number) =>
    setTodos((prev) => prev.filter((t) => t.id !== id));

  const doneCount = todos.filter((t) => t.done).length; // похідне значення

  return (
    <div>
      <h1>Мої задачі</h1>
      <AddTodoForm onAdd={addTodo} />
      <TodoList todos={todos} onToggle={toggleTodo} onDelete={deleteTodo} />
      <p>Виконано: {doneCount} з {todos.length}</p>
    </div>
  );
}
```

</details>

## ❌ Типові помилки початківців

| Помилка | Чому це проблема | Як правильно |
|---|---|---|
| `value={x}` без `onChange` | Поле «замерзає», React попереджає в консолі | Додати `onChange` або `readOnly` |
| Забули `e.preventDefault()` у `onSubmit` | Сторінка перезавантажується, стан зникає | Перший рядок обробника — `e.preventDefault()` |
| `name` у полі не збігається з ключем стану | `[name]: value` створює новий зайвий ключ, поле не оновлюється | Звіряйте `name` з типом форми |
| `setForm({ [name]: value })` без `...prev` | Інші поля зникають | `setForm(prev => ({ ...prev, [name]: value }))` |
| Для checkbox беруть `e.target.value` | `value` чекбокса — рядок `"on"`, а не `true/false` | Використовувати `checked` та `e.target.checked` |
| Число з input використовують як число | `e.target.value` — рядок, `"2" + 1 === "21"` | `Number(e.target.value)` |
| Дублювання стану (`filteredTodos` у `useState`) | Два джерела правди розсинхронізуються | Обчислювати похідні значення під час рендеру |
| Дочірній компонент змінює props напряму | Props тільки для читання | Передати callback `onSomething` від батька |
| `MouseEvent` без імпорту з `'react'` | Береться глобальний DOM-тип, помилка TS | `import type { MouseEvent } from 'react'` |

## 🏠 Домашнє завдання (~4 год)

Усі завдання робіть в одному Vite-проєкті (`react-ts`), кожне завдання — окремий компонент. Залийте проєкт на GitHub (репозиторій `react-forms-practice`) і надішліть посилання.

1. **Базовий — «Картка профілю» (1 год).** Форма редагування профілю: ім'я, прізвище, вік (`number`), місто (select), «Хочу отримувати новини» (checkbox). Праворуч — картка-прев'ю, що оновлюється наживо. Стан — один об'єкт з типом `UserProfile`. Вік зберігати як `number`.

2. **Середній — «Калькулятор чайових» з піднятим станом (1 год).** Компоненти: `BillInput` (сума чека), `TipSelector` (кнопки 5% / 10% / 15% та власний відсоток), `PeopleInput` (кількість людей), `Summary` (чайові та сума на людину). Стан — лише у батьківському `TipCalculator`; `Summary` отримує готові числа і **не має власного стану**. Не допускайте ділення на 0.

3. **Середній — «Форма доставки» з валідацією (1 год).** Поля: ім'я (мінімум 2 символи), телефон (формат `+380XXXXXXXXX`, перевірка через `/^\+380\d{9}$/`), місто, номер відділення (число > 0), коментар (необов'язково, максимум 200 символів — показувати лічильник `125/200`). Помилки — під полями. Кнопка «Оформити» неактивна (`disabled`), поки чекбокс «Дані правильні» не відмічено.

4. **⭐ Просунутий — «Кошик магазину» (1 год).** Компоненти `ProductCatalog`, `Cart`, `CartSummary`. Каталог із 5 товарів, кнопка «У кошик». У кошику — кількість кожного товару з кнопками `+`/`−` і видаленням. `CartSummary` показує загальну кількість і суму. Єдине джерело правди — масив `{ productId: number; quantity: number }[]` у батьківському `ShopPage`; суми обчислюються, а не зберігаються.

**Критерії оцінювання (100 балів):**

- [ ] 20 — усі поля контрольовані, немає попереджень у консолі
- [ ] 15 — обробники подій типізовані (`ChangeEvent`, `FormEvent`), немає `any`
- [ ] 15 — форми з кількома полями використовують один об'єкт стану і один `handleChange`
- [ ] 15 — валідація працює, повідомлення зрозумілі
- [ ] 20 — стан піднято правильно, немає дубльованого/похідного стану в `useState`
- [ ] 10 — код охайний: зрозумілі назви (`onX` / `handleX`), компоненти в окремих файлах
- [ ] 5 — репозиторій на GitHub з осмисленими commit-повідомленнями

## ❓ Питання для самоперевірки

1. Що таке контрольований компонент? Чим він відрізняється від неконтрольованого?
2. Чому без `onChange` у полі з `value` не можна нічого ввести?
3. Який тип має параметр обробника `onChange` для `<textarea>`? А для `onSubmit` форми?
4. Навіщо викликати `e.preventDefault()` в обробнику відправки?
5. Як одним обробником оновлювати кілька полів форми? Яку роль грає атрибут `name`?
6. Чому для чекбокса використовують `checked`, а не `value`?
7. Що означає «підняти стан»? Коли це потрібно?
8. Як дочірній компонент може змінити стан батька, якщо props лише для читання?
9. Що таке «single source of truth»? Наведіть приклад порушення.
10. Чи потрібно зберігати суму кошика в `useState`? Чому?

<details>
<summary>Відповіді (для викладача)</summary>

1. Контрольований — значення поля зберігається у стані React і передається через `value`, зміни йдуть через `onChange`. Неконтрольований — значення зберігає сам DOM, читаємо його за потреби (через `ref`).
2. React під час кожного рендеру ставить у поле значення зі стану; без `onChange` стан не змінюється, тож поле щоразу повертається до старого значення.
3. `ChangeEvent<HTMLTextAreaElement>`; `FormEvent<HTMLFormElement>`.
4. Щоб браузер не відправляв форму стандартним способом і не перезавантажував сторінку (стан загубився б).
5. Стан — об'єкт; у полях `name` збігається з ключами; в обробнику `const { name, value } = e.target; setForm(prev => ({ ...prev, [name]: value }))`.
6. `value` чекбокса — рядок (за замовчуванням `"on"`), а стан «відмічено/ні» — булеве `checked`.
7. Перенести стан у найближчого спільного батька компонентів, яким він потрібен, і передавати вниз через props. Потрібно, коли двом і більше компонентам потрібні ті самі дані.
8. Батько передає callback (`onChange`, `onAdd`), дитина його викликає з потрібними даними, а батько вже оновлює свій стан.
9. Кожні дані зберігаються в одному місці, решта обчислюється. Порушення: окремий стан `filteredTodos`, що копіює частину `todos`.
10. Ні — це похідне значення, його обчислюють з масиву товарів під час рендеру (`reduce`), інакше можна забути оновити.

</details>

## 📚 Корисні ресурси

- [react.dev — `<input>` (controlled inputs)](https://react.dev/reference/react-dom/components/input)
- [react.dev — Reacting to Input with State](https://react.dev/learn/reacting-to-input-with-state)
- [react.dev — Sharing State Between Components (lifting state up)](https://react.dev/learn/sharing-state-between-components)
- [react.dev — Choosing the State Structure](https://react.dev/learn/choosing-the-state-structure)
- [react.dev — Using TypeScript (типізація подій)](https://react.dev/learn/typescript)
- [React TypeScript Cheatsheet — Forms and Events](https://react-typescript-cheatsheet.netlify.app/docs/basic/getting-started/forms_and_events/)
- [MDN — Client-side form validation](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms/Form_validation)

**Наступний урок:** [09-useeffect-deep-dive.md](09-useeffect-deep-dive.md) — useEffect Deep Dive: side effects, cleanup, fetching
