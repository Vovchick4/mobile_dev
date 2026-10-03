# Урок 10. useRef: DOM та mutable значення

> **Модуль 2. TypeScript та Основи React** · Аудиторно: 2 год · Самостійно: 4 год

## 🎯 Мета уроку

Опанувати `useRef` — хук для двох задач: прямого доступу до DOM-елементів (фокус, скрол, вимірювання) і зберігання значень, які мають «жити» між рендерами, але не повинні викликати повторний рендер.

**Після уроку студент зможе:**

- створювати типізовані refs для DOM-елементів (`useRef<HTMLInputElement>(null)`) і безпечно ними користуватися;
- керувати фокусом і прокручуванням сторінки через ref;
- зберігати mutable значення (id таймера, лічильник, попереднє значення) без повторного рендеру;
- обирати між `useRef` і `useState` за допомогою простого правила;
- передавати ref у власний компонент як звичайний prop (React 19) і пояснити, чому `forwardRef` — застарілий підхід.

## 📋 Передумови

- Урок 07: `useState` і повторний рендер.
- Урок 08: контрольовані та неконтрольовані поля форми.
- Урок 09: `useEffect`, cleanup, таймери.
- Модуль 1: DOM-методи `focus()`, `scrollIntoView()`; `setInterval` / `clearInterval`.

## ⏱ План заняття (для викладача)

| Час | Етап | Що робимо |
|---|---|---|
| 0:00–0:10 | Розминка | Питання: «Як у ванільному JS поставити фокус в input?» (`document.querySelector(...).focus()`) — і чому в React так робити не варто |
| 0:10–0:35 | Теорія 1 | `useRef` для DOM: типізація, `null`, фокус, скрол; ref як prop у React 19 |
| 0:35–0:55 | Практика 1 | Форма пошуку з автофокусом; чат з автопрокручуванням |
| 0:55–1:05 | Перерва | — |
| 1:05–1:25 | Теорія 2 | Mutable значення: id таймера, лічильники, попереднє значення; ref vs state |
| 1:25–1:50 | Практика 2 | Секундомір із кнопками «Старт / Стоп / Коло» |
| 1:50–2:00 | Підсумки | Типові помилки, питання, ДЗ через Pull Request |

## 📖 Теорія

### 1. Що таке ref

`useRef` повертає звичайний об'єкт з однією властивістю `current`:

```tsx
const ref = useRef(0);
console.log(ref); // { current: 0 }
```

Особливості цього об'єкта:

1. React повертає **той самий** об'єкт при кожному рендері (на відміну від звичайної змінної, яка створюється заново).
2. Зміна `ref.current` **не викликає** повторний рендер.

**Аналогія:** state — це табло на стіні, яке бачать усі: змінив значення — всі побачили (рендер). Ref — це записник у кишені компонента: можна записати будь-що, але ніхто про це не дізнається, доки ви самі не подивитесь.

### 2. Ref на DOM-елемент

Іноді потрібно звернутися до справжнього DOM-елемента: поставити фокус, прокрутити до нього, виміряти розмір, запустити відео. Для цього:

1. створюємо ref: `useRef<HTMLInputElement>(null)`;
2. передаємо його в JSX-атрибут `ref`;
3. після рендеру React запише DOM-вузол у `ref.current`.

```tsx
import { useRef } from 'react';

export function SearchBox() {
  // тип елемента в generic, початкове значення — null (DOM-елемента ще немає)
  const inputRef = useRef<HTMLInputElement>(null);

  const handleFocusClick = () => {
    // ?. — бо до першого рендеру (або після unmount) current дорівнює null
    inputRef.current?.focus();
  };

  return (
    <div>
      <input ref={inputRef} placeholder="Пошук..." />
      <button onClick={handleFocusClick}>🔍 Перейти до пошуку</button>
    </div>
  );
}
// Клік на кнопку → курсор блимає в полі пошуку
```

Тип `inputRef` — `RefObject<HTMLInputElement | null>`. Тому TypeScript змушує перевіряти `null`:

```tsx
inputRef.current.focus();   // ❌ 'inputRef.current' is possibly 'null'
inputRef.current?.focus();  // ✅ optional chaining
if (inputRef.current) {     // ✅ narrowing
  inputRef.current.select();
}
```

Типи найпоширеніших елементів:

| JSX | Тип для `useRef<...>(null)` |
|---|---|
| `<input>` | `HTMLInputElement` |
| `<textarea>` | `HTMLTextAreaElement` |
| `<button>` | `HTMLButtonElement` |
| `<div>` | `HTMLDivElement` |
| `<ul>` / `<li>` | `HTMLUListElement` / `HTMLLIElement` |
| `<form>` | `HTMLFormElement` |
| `<video>` | `HTMLVideoElement` |
| `<canvas>` | `HTMLCanvasElement` |

> 💡 Не пам'ятаєте тип? Напишіть `useRef<HTML` і VS Code підкаже варіанти, або наведіть курсор на атрибут `ref` в елементі.

> ⚠️ У React 19 `useRef` **вимагає** аргумент: `useRef()` без значення — помилка TypeScript. Для DOM завжди пишіть `useRef<...>(null)`.

### 3. Коли `ref.current` заповнений

Під час рендеру DOM-елемента ще може не бути. React заповнює `ref.current` **після** того, як оновив DOM. Тому з DOM-ref працюємо:

- в обробниках подій (клік, submit);
- в `useEffect`.

```tsx
import { useEffect, useRef } from 'react';

export function LoginForm() {
  const emailRef = useRef<HTMLInputElement>(null);

  console.log('Під час рендеру:', emailRef.current); // перший раз: null

  useEffect(() => {
    // після першого рендеру — фокус на першому полі
    emailRef.current?.focus();
  }, []);

  return (
    <form>
      <input ref={emailRef} type="email" placeholder="Email" />
      <input type="password" placeholder="Пароль" />
    </form>
  );
}
```

> 💡 Для простого автофокусу є атрибут `autoFocus`: `<input autoFocus />`. Ref потрібен, коли фокус треба ставити за умовою: після помилки валідації, після відкриття модального вікна тощо.

### 4. Прокручування до елемента

Класична задача — чат, який автоматично прокручується до останнього повідомлення.

```tsx
import { useEffect, useRef, useState } from 'react';

export function Chat() {
  const [messages, setMessages] = useState<string[]>(['Привіт! 👋']);
  const bottomRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    // після кожного нового повідомлення прокручуємо до "якоря" внизу
    bottomRef.current?.scrollIntoView({ behavior: 'smooth' });
  }, [messages]);

  const addMessage = () =>
    setMessages((prev) => [...prev, `Повідомлення #${prev.length + 1}`]);

  return (
    <div>
      <div style={{ height: 200, overflowY: 'auto', border: '1px solid #ccc' }}>
        {messages.map((m, i) => (
          <p key={i}>{m}</p>
        ))}
        <div ref={bottomRef} /> {/* невидимий якір */}
      </div>
      <button onClick={addMessage}>Надіслати</button>
    </div>
  );
}
```

> 💡 Тут `key={i}` допустимий, бо повідомлення лише додаються в кінець і ніколи не переставляються. Для списків, які можна сортувати чи видаляти, використовуйте стабільний `id`.

### 5. Ref як prop у React 19 (і чому `forwardRef` — legacy)

Що робити, якщо `<input>` знаходиться всередині **вашого** компонента `TextField`, а фокус треба поставити з батька? Потрібно «прокинути» ref.

У **React 19** `ref` — це звичайний prop для функціональних компонентів:

```tsx
import { useRef } from 'react';
import type { Ref } from 'react';

type TextFieldProps = {
  label: string;
  ref?: Ref<HTMLInputElement>; // ref — звичайний prop
};

function TextField({ label, ref }: TextFieldProps) {
  return (
    <label>
      {label}
      <input ref={ref} />
    </label>
  );
}

export function ContactForm() {
  const nameRef = useRef<HTMLInputElement>(null);

  return (
    <>
      <TextField label="Ім'я" ref={nameRef} />
      <button onClick={() => nameRef.current?.focus()}>Заповнити ім'я</button>
    </>
  );
}
```

До React 19 так зробити було не можна: `ref` «перехоплювався» React і не потрапляв у props. Доводилося обгортати компонент у `forwardRef`:

```tsx
// ⚠️ Застарілий (legacy) підхід — ви побачите його в старому коді та бібліотеках
import { forwardRef } from 'react';

const OldTextField = forwardRef<HTMLInputElement, { label: string }>(
  function OldTextField({ label }, ref) {
    return (
      <label>
        {label}
        <input ref={ref} />
      </label>
    );
  },
);
```

> 💡 У новому коді на React 19 використовуйте `ref` як prop. `forwardRef` ще працює, але в майбутніх версіях його планують прибрати. На співбесіді корисно знати обидва варіанти.

### 6. Ref для mutable значень

Друга роль `useRef` — «пам'ять» компонента, що не впливає на те, що бачить користувач.

#### Id таймера

Щоб зупинити інтервал з **іншого** обробника, треба десь зберегти його id. Звичайна змінна не підходить (зникне при наступному рендері), state — зайвий (id не показується на екрані).

```tsx
import { useRef, useState } from 'react';

export function Stopwatch() {
  const [ms, setMs] = useState(0);
  const [isRunning, setIsRunning] = useState(false);
  // ReturnType<typeof setInterval> — правильний тип і в браузері, і в Node
  const intervalRef = useRef<ReturnType<typeof setInterval> | null>(null);

  const start = () => {
    if (intervalRef.current !== null) return; // вже запущено
    setIsRunning(true);
    intervalRef.current = setInterval(() => setMs((prev) => prev + 100), 100);
  };

  const stop = () => {
    if (intervalRef.current !== null) {
      clearInterval(intervalRef.current);
      intervalRef.current = null;
    }
    setIsRunning(false);
  };

  return (
    <div>
      <h2>{(ms / 1000).toFixed(1)} с</h2>
      <button onClick={start} disabled={isRunning}>Старт</button>
      <button onClick={stop} disabled={!isRunning}>Стоп</button>
    </div>
  );
}
// Старт → 0.1, 0.2, 0.3 ... → Стоп → число завмирає
```

> ⚠️ Якщо компонент можуть прибрати з екрана під час роботи таймера, додайте cleanup: `useEffect(() => () => { if (intervalRef.current) clearInterval(intervalRef.current); }, []);`

#### Лічильник без рендеру

```tsx
import { useRef, useState } from 'react';

export function LikeButton() {
  const [likes, setLikes] = useState(0);
  const clicksRef = useRef(0); // технічна статистика, на екрані не показується

  const handleClick = () => {
    clicksRef.current += 1; // жодного рендеру
    setLikes((l) => l + 1);
    console.log(`Усього кліків за сесію: ${clicksRef.current}`);
  };

  return <button onClick={handleClick}>❤️ {likes}</button>;
}
```

#### Попереднє значення

Іноді треба знати, яким було значення **до** зміни: наприклад, щоб залогувати «ціна змінилась з 100 на 120» або запустити анімацію. Ref зручно використовувати для цього в ефектах і обробниках:

```tsx
import { useEffect, useRef } from 'react';

export function PriceTag({ price }: { price: number }) {
  const prevPriceRef = useRef(price);

  useEffect(() => {
    const prev = prevPriceRef.current;
    if (prev !== price) {
      console.log(`Ціна змінилась: ${prev} → ${price}`);
    }
    prevPriceRef.current = price; // запам'ятовуємо для наступного разу
  }, [price]);

  return <span>{price} грн</span>;
}
// price: 100 → 120  ⇒ у консолі "Ціна змінилась: 100 → 120"
```

Якщо ж попереднє значення треба **показати на екрані** (наприклад, стрілку ⬆/⬇), React рекомендує зберігати його у state і порівнювати під час рендеру — бо читати `ref.current` під час рендеру не можна (див. правило нижче):

```tsx
import { useState } from 'react';

export function PriceTrend({ price }: { price: number }) {
  const [prevPrice, setPrevPrice] = useState(price);
  const [trend, setTrend] = useState<'up' | 'down' | null>(null);

  if (price !== prevPrice) {
    // дозволений виняток: оновлення стану під час рендеру за умовою
    setTrend(price > prevPrice ? 'up' : 'down');
    setPrevPrice(price);
  }

  return (
    <span>
      {price} грн {trend === 'up' && '⬆'} {trend === 'down' && '⬇'}
    </span>
  );
}
```

### 7. Головне правило refs

> ⚠️ **Не читайте і не змінюйте `ref.current` під час рендеру** (у тілі компонента поза обробниками та ефектами). Рендер має бути чистим. Ref-и — для обробників подій і ефектів.

```tsx
function Bad() {
  const renderCount = useRef(0);
  renderCount.current++;                  // ❌ зміна під час рендеру
  return <p>{renderCount.current}</p>;    // ❌ читання під час рендеру — значення може бути неактуальним
}
```

Якщо значення потрібно показати в JSX — це state.

### 8. Ref vs State

| | `useState` | `useRef` |
|---|---|---|
| Повертає | `[value, setValue]` | `{ current: value }` |
| Зміна викликає рендер? | ✅ Так | ❌ Ні |
| Як змінювати | Лише через `setValue` | Напряму: `ref.current = x` |
| Коли оновлюється значення | На наступному рендері | Одразу |
| Можна читати в JSX? | ✅ Так | ❌ Ні (крім передачі самого ref в атрибут `ref`) |
| Типові приклади | Текст поля, список, відкрито/закрито | DOM-елемент, id таймера, AbortController, попереднє значення для ефекту |

**Правило одного питання:** «Чи має користувач **побачити** зміну цього значення?» Так → `useState`. Ні → `useRef`.

### 9. Неконтрольоване поле через ref

Для дуже простих форм (наприклад, одне поле підписки) можна не тримати значення у state, а прочитати його з DOM у момент відправки:

```tsx
import { useRef } from 'react';
import type { FormEvent } from 'react';

export function NewsletterForm() {
  const emailRef = useRef<HTMLInputElement>(null);

  const handleSubmit = (e: FormEvent<HTMLFormElement>) => {
    e.preventDefault();
    const email = emailRef.current?.value ?? '';
    console.log('Підписка:', email);
    e.currentTarget.reset(); // очищаємо поля форми засобами браузера
  };

  return (
    <form onSubmit={handleSubmit}>
      <input ref={emailRef} type="email" defaultValue="" required />
      <button type="submit">Підписатися</button>
    </form>
  );
}
```

Зверніть увагу: `defaultValue` замість `value` — це початкове значення неконтрольованого поля. Для форм з валідацією «на льоту» та залежними полями використовуйте контрольовані компоненти (урок 08).

## 🛠 Практика в класі

### Завдання 1. Пошук з фокусом і очищенням (15 хв)

Створіть компонент `ProductSearch`:

- при відкритті сторінки фокус автоматично в полі пошуку (через `useRef` + `useEffect`);
- кнопка «✕ Очистити» очищає поле (поле — контрольоване) **і повертає в нього фокус**;
- натискання `Escape` у полі теж очищає його.

<details>
<summary>Рішення</summary>

```tsx
import { useEffect, useRef, useState } from 'react';
import type { KeyboardEvent } from 'react';

export function ProductSearch() {
  const [query, setQuery] = useState('');
  const inputRef = useRef<HTMLInputElement>(null);

  useEffect(() => {
    inputRef.current?.focus();
  }, []);

  const clear = () => {
    setQuery('');
    inputRef.current?.focus();
  };

  const handleKeyDown = (e: KeyboardEvent<HTMLInputElement>) => {
    if (e.key === 'Escape') clear();
  };

  return (
    <div>
      <input
        ref={inputRef}
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        onKeyDown={handleKeyDown}
        placeholder="Пошук товарів..."
      />
      <button onClick={clear} disabled={!query}>✕ Очистити</button>
      <p>Шукаємо: {query || '—'}</p>
    </div>
  );
}
```

</details>

### Завдання 2. Чат із власним полем вводу (20 хв)

На основі прикладу `Chat` з теорії зробіть:

- компонент `MessageInput` з props `onSend: (text: string) => void` і `ref?: Ref<HTMLInputElement>` (React 19, без `forwardRef`);
- `Chat` зберігає повідомлення, після надсилання прокручує список донизу і повертає фокус у `MessageInput` через ref;
- порожні повідомлення не надсилаються.

<details>
<summary>Рішення</summary>

```tsx
import { useEffect, useRef, useState } from 'react';
import type { FormEvent, Ref } from 'react';

type Message = { id: number; text: string };

type MessageInputProps = {
  onSend: (text: string) => void;
  ref?: Ref<HTMLInputElement>;
};

function MessageInput({ onSend, ref }: MessageInputProps) {
  const [text, setText] = useState('');

  const handleSubmit = (e: FormEvent<HTMLFormElement>) => {
    e.preventDefault();
    if (!text.trim()) return;
    onSend(text.trim());
    setText('');
  };

  return (
    <form onSubmit={handleSubmit}>
      <input ref={ref} value={text} onChange={(e) => setText(e.target.value)} />
      <button type="submit">➤</button>
    </form>
  );
}

export function Chat() {
  const [messages, setMessages] = useState<Message[]>([]);
  const bottomRef = useRef<HTMLDivElement>(null);
  const inputRef = useRef<HTMLInputElement>(null);

  useEffect(() => {
    bottomRef.current?.scrollIntoView({ behavior: 'smooth' });
  }, [messages]);

  const send = (text: string) => {
    setMessages((prev) => [...prev, { id: Date.now(), text }]);
    inputRef.current?.focus();
  };

  return (
    <div>
      <div style={{ height: 240, overflowY: 'auto', border: '1px solid #ccc', padding: 8 }}>
        {messages.map((m) => (
          <p key={m.id}>💬 {m.text}</p>
        ))}
        <div ref={bottomRef} />
      </div>
      <MessageInput ref={inputRef} onSend={send} />
    </div>
  );
}
```

</details>

### Завдання 3. Секундомір з колами (25 хв)

Розширте `Stopwatch` з теорії:

- кнопки «Старт», «Стоп», «Коло», «Скинути»;
- «Коло» додає поточний час у список кіл (state), «Скинути» зупиняє таймер і очищає все;
- id інтервалу — у ref; cleanup при unmount;
- додатково: у ref рахуйте, скільки разів натискали «Старт», і виводьте це в консоль (без рендеру).

<details>
<summary>Рішення</summary>

```tsx
import { useEffect, useRef, useState } from 'react';

export function LapStopwatch() {
  const [ms, setMs] = useState(0);
  const [laps, setLaps] = useState<number[]>([]);
  const [isRunning, setIsRunning] = useState(false);
  const intervalRef = useRef<ReturnType<typeof setInterval> | null>(null);
  const startCountRef = useRef(0);

  const stopTimer = () => {
    if (intervalRef.current !== null) {
      clearInterval(intervalRef.current);
      intervalRef.current = null;
    }
  };

  // cleanup при видаленні компонента: зупиняємо таймер, якщо він ще працює
  useEffect(() => {
    return () => {
      // тут нам потрібне саме актуальне значення ref на момент unmount
      if (intervalRef.current !== null) clearInterval(intervalRef.current);
    };
  }, []);

  const start = () => {
    if (intervalRef.current !== null) return;
    startCountRef.current += 1;
    console.log('Запусків:', startCountRef.current);
    setIsRunning(true);
    intervalRef.current = setInterval(() => setMs((p) => p + 10), 10);
  };

  const stop = () => {
    stopTimer();
    setIsRunning(false);
  };

  const reset = () => {
    stop();
    setMs(0);
    setLaps([]);
  };

  const format = (value: number) => (value / 1000).toFixed(2);

  return (
    <div>
      <h2>{format(ms)} с</h2>
      <button onClick={start} disabled={isRunning}>Старт</button>
      <button onClick={stop} disabled={!isRunning}>Стоп</button>
      <button onClick={() => setLaps((prev) => [...prev, ms])} disabled={!isRunning}>Коло</button>
      <button onClick={reset}>Скинути</button>
      <ol>
        {laps.map((lap, i) => (
          <li key={i}>{format(lap)} с</li>
        ))}
      </ol>
    </div>
  );
}
```

Ефект нічого не робить при монтуванні, лише повертає cleanup, який спрацює при видаленні компонента.

</details>

## ❌ Типові помилки початківців

| Помилка | Чому це проблема | Як правильно |
|---|---|---|
| `useRef<HTMLInputElement>()` без `null` | У React 19 аргумент обов'язковий, помилка TS | `useRef<HTMLInputElement>(null)` |
| `inputRef.current.focus()` без перевірки | `current` може бути `null` | `inputRef.current?.focus()` |
| Звернення до DOM-ref під час рендеру | Елемент ще не створений, `current === null` | Працювати з ref в обробниках та `useEffect` |
| Показують `ref.current` в JSX і чекають оновлення | Зміна ref не викликає рендер — екран не оновиться | Значення для екрана — у `useState` |
| Id таймера у звичайній змінній `let id` | Змінна обнуляється при кожному рендері | `useRef` для id |
| Id таймера в `useState` | Зайвий рендер, і нове значення доступне лише на наступному рендері | `useRef` |
| `document.querySelector` замість ref | Обходить React, ламається при кількох екземплярах компонента | `useRef` + атрибут `ref` |
| Новий код з `forwardRef` | Застарілий API в React 19 | `ref` як звичайний prop |
| `useRef<number>(null)` для таймера | У браузері компілюється, але ламається, щойно в проєкті з'являються типи Node (там `setInterval` повертає `Timeout`, а не `number`) | `useRef<ReturnType<typeof setInterval> \| null>(null)` — працює скрізь |

## 🏠 Домашнє завдання (~4 год)

**Здача через GitHub Pull Request.** Створіть репозиторій `react-refs-practice` (Vite + `react-ts`). Для кожного завдання — окрема гілка (`git switch -c feature/otp-input` тощо) і окремий Pull Request у `main` з коротким описом «що зроблено» та скріншотом/GIF. Надішліть викладачу посилання на репозиторій з відкритими PR.

1. **Базовий — «Модальне вікно» (45 хв).** Кнопка «Відкрити» показує модальне вікно з формою (ім'я, email). При відкритті фокус автоматично в полі «Ім'я». Закриття — кнопкою «✕» або клавішею `Escape` (підписка на `keydown` з cleanup). Після закриття фокус повертається на кнопку «Відкрити» (ref на кнопку).

2. **Середній — «Поле для OTP-коду» (1 год 15 хв).** 6 окремих полів по одній цифрі. Після введення цифри фокус автоматично переходить у наступне поле, `Backspace` у порожньому полі — у попереднє. Refs зберігайте в масиві: `const inputsRef = useRef<(HTMLInputElement | null)[]>([]);` і `ref={(el) => { inputsRef.current[i] = el; }}`. Коли всі 6 цифр введено — показати «Код: 123456».

3. **Середній — «Галерея зі скролом» (1 год).** Горизонтальна стрічка з 10 картинок (`https://picsum.photos/id/{n}/300/200`) і кнопки `◀` / `▶`, що прокручують контейнер на ширину однієї картинки (`containerRef.current?.scrollBy({ left: 300, behavior: 'smooth' })`). Плюс кнопка «На початок».

4. **⭐ Просунутий — «Тест швидкості друку» (1 год).** Показується речення; користувач вводить його в поле. Таймер стартує з першою літерою (момент старту — у `useRef<number | null>` через `Date.now()`), закінчується, коли текст збігся. Показати час і швидкість (символів за хвилину). Окремий компонент `TypingInput` приймає `ref` як prop (React 19), батько кнопкою «Ще раз» скидає все і ставить фокус у поле.

**Критерії оцінювання (100 балів):**

- [ ] 20 — DOM-refs типізовані правильно, `null` обробляється (`?.` або narrowing)
- [ ] 20 — правильний вибір ref vs state (нічого з екрана не зберігається лише в ref; технічні значення — не у state)
- [ ] 15 — таймери/підписки мають cleanup
- [ ] 15 — ref передається у власний компонент як prop (React 19), без `forwardRef`
- [ ] 10 — UX: фокус і скрол працюють так, як описано
- [ ] 20 — здача через гілки та Pull Requests: зрозумілі назви гілок, опис PR, осмислені commits

## ❓ Питання для самоперевірки

1. Що повертає `useRef`? Чим цей об'єкт відрізняється від звичайної змінної в тілі компонента?
2. Чи викликає зміна `ref.current` повторний рендер?
3. Як типізувати ref на `<textarea>`? Чому початкове значення `null`?
4. Чому TypeScript вимагає `?.` при виклику `inputRef.current.focus()`?
5. Де можна безпечно працювати з DOM-ref, а де — ні?
6. Як передати ref у власний компонент у React 19? Як це робили раніше?
7. Чому id інтервалу краще зберігати в ref, а не в state чи звичайній змінній?
8. Сформулюйте правило вибору між `useRef` і `useState`.
9. Що таке неконтрольоване поле і як прочитати його значення?

<details>
<summary>Відповіді (для викладача)</summary>

1. Об'єкт `{ current: initialValue }`. React повертає той самий об'єкт між рендерами, а звичайна змінна створюється заново при кожному рендері.
2. Ні.
3. `useRef<HTMLTextAreaElement>(null)`. Під час першого рендеру DOM-елемента ще не існує, React запише його в `current` після оновлення DOM; після unmount знову буде `null`.
4. Тип — `RefObject<HTMLInputElement | null>`, тобто `current` може бути `null`.
5. Безпечно — в обробниках подій і в `useEffect`. Не можна — під час рендеру (у тілі компонента).
6. React 19: оголосити `ref?: Ref<HTMLInputElement>` у типі props і передати його на DOM-елемент. Раніше — обгортали компонент у `forwardRef`.
7. Id не показується на екрані, тому state викликав би зайвий рендер; звичайна змінна втратила б значення при наступному рендері; ref зберігає значення між рендерами без рендеру.
8. Якщо зміна значення має відобразитися на екрані — `useState`; якщо значення потрібне лише для логіки (обробників, ефектів) — `useRef`.
9. Поле, значення якого зберігає DOM, а не React-стан. Задаємо `defaultValue`, а значення читаємо через `ref.current.value` (наприклад, у `onSubmit`).

</details>

## 📚 Корисні ресурси

- [react.dev — Referencing Values with Refs](https://react.dev/learn/referencing-values-with-refs)
- [react.dev — Manipulating the DOM with Refs](https://react.dev/learn/manipulating-the-dom-with-refs)
- [react.dev — useRef (reference)](https://react.dev/reference/react/useRef)
- [react.dev — React 19: ref as a prop](https://react.dev/blog/2024/12/05/react-19#ref-as-a-prop)
- [react.dev — forwardRef (legacy)](https://react.dev/reference/react/forwardRef)
- [MDN — Element.scrollIntoView()](https://developer.mozilla.org/en-US/docs/Web/API/Element/scrollIntoView)
- [MDN — HTMLElement.focus()](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/focus)

**Наступний урок:** [11-custom-hooks.md](11-custom-hooks.md) — Custom Hooks
