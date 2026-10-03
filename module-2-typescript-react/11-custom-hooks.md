# Урок 11. Custom Hooks

> **Модуль 2. TypeScript та Основи React** · Аудиторно: 2 год · Самостійно: 4 год

## 🎯 Мета уроку

Навчитися виносити повторювану логіку зі `useState`, `useEffect` і `useRef` у власні хуки (custom hooks), типізувати їх через generics і робити компоненти коротшими та зрозумілішими.

**Після уроку студент зможе:**

- пояснити правила хуків (Rules of Hooks) і чому вони існують;
- виносити логіку компонента в custom hook з назвою `useX`;
- написати типізовані хуки `useToggle`, `useLocalStorage<T>`, `useFetch<T>`, `useDebounce<T>`;
- обирати, що повертати з хука: tuple з `as const` чи об'єкт;
- описати, як протестувати хук за допомогою `renderHook`.

## 📋 Передумови

- Урок 04: generics (`function identity<T>(value: T): T`).
- Уроки 07, 09, 10: `useState`, `useEffect` з cleanup і `AbortController`, `useRef`.
- Модуль 1, урок 08: JSON (`JSON.stringify` / `JSON.parse`); `localStorage`.

## ⏱ План заняття (для викладача)

| Час | Етап | Що робимо |
|---|---|---|
| 0:00–0:10 | Розминка | Показуємо два компоненти з однаковим кодом підписки на `resize` — «що тут не так?» |
| 0:10–0:30 | Теорія 1 | Rules of Hooks, що таке custom hook, `useWindowWidth`, `useToggle`, tuple `as const` vs об'єкт |
| 0:30–0:50 | Практика 1 | `useToggle` і `useLocalStorage<T>` для теми та нотаток |
| 0:50–1:00 | Перерва | — |
| 1:00–1:20 | Теорія 2 | `useFetch<T>`, `useDebounce<T>`, як тестувати хуки |
| 1:20–1:50 | Практика 2 | Пошук товарів з `useDebounce` + `useFetch` |
| 1:50–2:00 | Підсумки | Типові помилки, питання, ДЗ через PR |

## 📖 Теорія

### 1. Проблема: дубльована логіка

Згадайте компонент `WindowSize` з уроку 09. Тепер уявіть, що ширина вікна потрібна ще в `Header` (показати «бургер» на мобільних) і в `ProductGrid` (2 чи 4 колонки). Копіювати однаковий `useState` + `useEffect` у три місця — погано: виправили баг в одному — забули в іншому.

**Custom hook** — це звичайна функція, назва якої починається з `use` і яка всередині викликає інші хуки. Вона дозволяє винести логіку в одне місце і перевикористовувати.

**Аналогія:** кавомашина. Щоразу молоти зерна, гріти воду й пропускати її під тиском вручну — довго. Ви «пакуєте» цей процес у кнопку «Еспресо». Custom hook — це така кнопка для React-логіки.

```tsx
// src/hooks/useWindowWidth.ts
import { useEffect, useState } from 'react';

export function useWindowWidth(): number {
  const [width, setWidth] = useState(window.innerWidth);

  useEffect(() => {
    const handleResize = () => setWidth(window.innerWidth);
    window.addEventListener('resize', handleResize);
    return () => window.removeEventListener('resize', handleResize);
  }, []);

  return width;
}
```

```tsx
// використання — один рядок замість десяти
import { useWindowWidth } from './hooks/useWindowWidth';

function Header() {
  const width = useWindowWidth();
  return <header>{width < 768 ? '☰ Меню' : 'Головна · Каталог · Кошик'}</header>;
}

function ProductGrid() {
  const width = useWindowWidth();
  const columns = width < 768 ? 2 : 4;
  return <p>Колонок: {columns}</p>;
}
```

> 💡 Custom hooks діляться **логікою**, а не **станом**. `Header` і `ProductGrid` мають кожен свій власний `useState` усередині `useWindowWidth`. Це як два однакові рецепти — дві окремі страви.

### 2. Rules of Hooks — правила хуків

1. **Викликайте хуки лише на верхньому рівні** компонента чи custom hook — не в умовах, циклах, вкладених функціях і не після `return`.
2. **Викликайте хуки лише з React-функцій** — з компонентів або інших custom hooks, а не зі звичайних функцій.
3. **Назва custom hook починається з `use`** + велика літера: `useCart`, `useAuth`. Так React і ESLint розуміють, що це хук, і перевіряють правила.

Чому? React не знає «імен» ваших станів. Він запам'ятовує хуки **за порядком виклику**: перший `useState`, другий `useState`, перший `useEffect`... Якщо хук викликається лише інколи (в `if`), порядок «з'їжджає», і React плутає стани.

```tsx
function Profile({ isLoggedIn }: { isLoggedIn: boolean }) {
  // ❌ Хук в умові: при зміні isLoggedIn порядок хуків змінюється
  if (isLoggedIn) {
    const [name, setName] = useState('');
  }

  // ❌ Хук після раннього return
  if (!isLoggedIn) return <p>Увійдіть</p>;
  const [tab, setTab] = useState('info');

  // ...
}

function ProfileFixed({ isLoggedIn }: { isLoggedIn: boolean }) {
  // ✅ Усі хуки — на початку, безумовно
  const [name, setName] = useState('');
  const [tab, setTab] = useState('info');

  if (!isLoggedIn) return <p>Увійдіть</p>; // умова — вже ПІСЛЯ хуків
  // ...
}
```

ESLint-плагін `eslint-plugin-react-hooks` (є в шаблоні Vite) підсвічує такі помилки правилом `react-hooks/rules-of-hooks`.

> ⚠️ Не називайте `useSomething` звичайну функцію, яка не викликає жодного хука (наприклад, `useFormatPrice`). Для неї достатньо назви `formatPrice`.

### 3. `useToggle` і tuple `as const`

Найпростіший корисний хук — перемикач `true/false` для модалок, меню, спойлерів.

```tsx
// src/hooks/useToggle.ts
import { useState } from 'react';

export function useToggle(initialValue = false) {
  const [value, setValue] = useState(initialValue);
  const toggle = () => setValue((v) => !v);
  return [value, toggle] as const; // tuple, як у useState
}
```

```tsx
import { useToggle } from './hooks/useToggle';

function FaqItem({ question, answer }: { question: string; answer: string }) {
  const [isOpen, toggleOpen] = useToggle();
  return (
    <div>
      <button onClick={toggleOpen}>{isOpen ? '▼' : '▶'} {question}</button>
      {isOpen && <p>{answer}</p>}
    </div>
  );
}
```

Навіщо `as const`? Без нього TypeScript виводить тип **масиву**, де кожен елемент — «або boolean, або функція»:

```ts
const a = [true, () => {}];
// тип: (boolean | (() => void))[]   ← isOpen може бути функцією?! 😱

const b = [true, () => {}] as const;
// тип: readonly [boolean, () => void]  ← tuple: позиція 0 — boolean, позиція 1 — функція ✅
```

### 4. Tuple чи об'єкт?

| Повертаємо | Приклад | Коли обирати |
|---|---|---|
| Tuple `[a, b] as const` | `const [isOpen, toggle] = useToggle()` | 2 значення, хук часто використовують кілька разів в одному компоненті — легко дати свої назви |
| Об'єкт `{ a, b, c }` | `const { data, isLoading, error } = useFetch(url)` | 3+ значень, порядок неважливий, можна брати лише потрібні |

```tsx
// tuple: легко перейменувати
const [isMenuOpen, toggleMenu] = useToggle();
const [isCartOpen, toggleCart] = useToggle();

// об'єкт: перейменування через деструктуризацію з двокрапкою
const { data: users, isLoading } = useFetch<User[]>('/api/users');
```

### 5. `useLocalStorage<T>` — стан, що переживає перезавантаження

Хочемо, щоб тема (світла/темна), кошик чи нотатки не зникали після F5. Робимо хук з тим самим інтерфейсом, що й `useState`, але який синхронізує значення з `localStorage`. Generic `<T>` дозволяє зберігати будь-який тип.

```tsx
// src/hooks/useLocalStorage.ts
import { useEffect, useState } from 'react';

export function useLocalStorage<T>(key: string, initialValue: T) {
  // lazy initializer: читаємо localStorage лише один раз, при першому рендері
  const [value, setValue] = useState<T>(() => {
    try {
      const saved = localStorage.getItem(key);
      return saved !== null ? (JSON.parse(saved) as T) : initialValue;
    } catch {
      // зіпсований JSON або localStorage недоступний
      return initialValue;
    }
  });

  // при кожній зміні — записуємо (side effect → useEffect)
  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue] as const;
}
```

```tsx
import { useLocalStorage } from './hooks/useLocalStorage';

type Theme = 'light' | 'dark';

function ThemeSwitcher() {
  // T виводиться як Theme завдяки явному generic
  const [theme, setTheme] = useLocalStorage<Theme>('theme', 'light');

  return (
    <button onClick={() => setTheme(theme === 'light' ? 'dark' : 'light')}>
      {theme === 'light' ? '🌙 Темна тема' : '☀️ Світла тема'}
    </button>
  );
}
// Перемкнули на темну, натиснули F5 → тема залишилась темною
// У DevTools → Application → Local Storage: theme = "dark"
```

> 💡 `setValue`, який повертає хук, — це справжній setter з `useState`, тож працює і функціональне оновлення: `setTodos(prev => [...prev, newTodo])`.

> ⚠️ `JSON.parse(saved) as T` — це обіцянка компілятору, а не перевірка. Якщо в `localStorage` під цим ключем лежить щось інше, TypeScript не врятує. Використовуйте унікальні ключі (`shop:cart`, `notes:list`).

### 6. `useFetch<T>` — завантаження даних одним рядком

Логіка з уроку 09 (стани loading/error/data, `AbortController`) повторюється в кожному компоненті, що ходить на сервер. Пакуємо її в generic-хук:

```tsx
// src/hooks/useFetch.ts
import { useEffect, useState } from 'react';

type FetchResult<T> = {
  data: T | null;
  isLoading: boolean;
  error: string | null;
};

export function useFetch<T>(url: string | null): FetchResult<T> {
  const [data, setData] = useState<T | null>(null);
  const [isLoading, setIsLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    if (!url) return; // null → нічого не завантажуємо (зручно для пошуку)

    const controller = new AbortController();

    async function load(requestUrl: string) {
      setIsLoading(true);
      setError(null);
      try {
        const res = await fetch(requestUrl, { signal: controller.signal });
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        const json: T = await res.json();
        setData(json);
        setIsLoading(false);
      } catch (err) {
        if (err instanceof DOMException && err.name === 'AbortError') return;
        setError(err instanceof Error ? err.message : 'Невідома помилка');
        setIsLoading(false);
      }
    }

    load(url);
    return () => controller.abort();
  }, [url]);

  return { data, isLoading, error };
}
```

```tsx
import { useFetch } from './hooks/useFetch';

type Todo = { id: number; title: string; completed: boolean };

function TodoPreview() {
  const { data: todos, isLoading, error } = useFetch<Todo[]>(
    'https://jsonplaceholder.typicode.com/todos?_limit=5',
  );

  if (isLoading) return <p>Завантаження...</p>;
  if (error) return <p>Помилка: {error}</p>;
  if (!todos) return null;

  return (
    <ul>
      {todos.map((t) => (
        <li key={t.id}>{t.completed ? '✅' : '⬜'} {t.title}</li>
      ))}
    </ul>
  );
}
```

Тепер компонент описує **що** показати, а **як** завантажувати — схована в хуку. TypeScript знає, що `todos` — це `Todo[] | null`.

### 7. `useDebounce<T>` — «почекай, поки користувач допише»

Якщо на кожну літеру в пошуку відправляти запит, при введенні «навушники» полетить 9 запитів. **Debounce** — відкладене оновлення: значення змінюється лише тоді, коли користувач зупинився на `delay` мілісекунд.

**Аналогія:** ліфт не їде, щойно зайшла перша людина, — він чекає кілька секунд, поки всі зайдуть, і їде один раз.

```tsx
// src/hooks/useDebounce.ts
import { useEffect, useState } from 'react';

export function useDebounce<T>(value: T, delay = 500): T {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    const timerId = setTimeout(() => setDebouncedValue(value), delay);
    // нова літера → скасовуємо попередній таймер
    return () => clearTimeout(timerId);
  }, [value, delay]);

  return debouncedValue;
}
```

Хуки чудово комбінуються:

```tsx
import { useState } from 'react';
import { useDebounce } from './hooks/useDebounce';
import { useFetch } from './hooks/useFetch';

type Product = { id: number; title: string; price: number };
type ProductsResponse = { products: Product[]; total: number };

export function ProductSearch() {
  const [query, setQuery] = useState('');
  const debouncedQuery = useDebounce(query.trim(), 500);

  // якщо введено менше 2 символів — url = null, запит не відправляється
  const url =
    debouncedQuery.length >= 2
      ? `https://dummyjson.com/products/search?q=${encodeURIComponent(debouncedQuery)}`
      : null;

  const { data, isLoading, error } = useFetch<ProductsResponse>(url);

  return (
    <div>
      <input value={query} onChange={(e) => setQuery(e.target.value)} placeholder="Пошук товарів" />
      {isLoading && <p>Шукаємо...</p>}
      {error && <p>Помилка: {error}</p>}
      {data && url && (
        <ul>
          {data.products.map((p) => (
            <li key={p.id}>{p.title} — ${p.price}</li>
          ))}
        </ul>
      )}
    </div>
  );
}
// Швидко вводимо "phone" → лише ОДИН запит через 0.5 с після останньої літери
```

### 8. Де зберігати хуки

```
src/
  hooks/
    useToggle.ts
    useLocalStorage.ts
    useFetch.ts
    useDebounce.ts
  components/
  App.tsx
```

Один хук — один файл з тією самою назвою. Хук, що потрібен лише одному компоненту, можна тримати поруч із ним (`features/cart/useCart.ts`) — про структуру проєкту поговоримо в уроці 13.

### 9. Як тестувати хуки (ідея)

Хук — це функція, але викликати її поза компонентом не можна. Для тестів використовують `renderHook` з бібліотеки React Testing Library: вона створює «невидимий» тестовий компонент і викликає в ньому ваш хук.

```bash
npm install -D vitest @testing-library/react jsdom
```

```ts
// src/hooks/useToggle.test.ts
// (у vite.config.ts додайте test: { environment: 'jsdom' } і в package.json скрипт "test": "vitest")
import { renderHook, act } from '@testing-library/react';
import { describe, it, expect } from 'vitest';
import { useToggle } from './useToggle';

describe('useToggle', () => {
  it('за замовчуванням false', () => {
    const { result } = renderHook(() => useToggle());
    expect(result.current[0]).toBe(false);
  });

  it('toggle перемикає значення', () => {
    const { result } = renderHook(() => useToggle(true));
    act(() => result.current[1]()); // act — дочекатися оновлення стану
    expect(result.current[0]).toBe(false);
  });
});
// npm run test →  ✓ useToggle (2 tests)
```

`result.current` — те, що повернув хук під час останнього рендеру. Детально тестування не входить у цей модуль, але навіть 2–3 тести для хуків у фінальному проєкті — великий плюс на співбесіді.

## 🛠 Практика в класі

### Завдання 1. `useToggle` і `useCounter` (10 хв)

Напишіть `useToggle` (з теорії) і `useCounter(initial = 0, step = 1)`, що повертає об'єкт `{ count, increment, decrement, reset }`. Використайте обидва в компоненті «Кількість товару»: кнопки `−` / `+`, «Скинути», а також перемикач «Показати опис товару».

<details>
<summary>Рішення</summary>

```tsx
// src/hooks/useCounter.ts
import { useState } from 'react';

export function useCounter(initial = 0, step = 1) {
  const [count, setCount] = useState(initial);

  return {
    count,
    increment: () => setCount((c) => c + step),
    decrement: () => setCount((c) => c - step),
    reset: () => setCount(initial),
  };
}
```

```tsx
// src/components/ProductQuantity.tsx
import { useCounter } from '../hooks/useCounter';
import { useToggle } from '../hooks/useToggle';

export function ProductQuantity() {
  const { count, increment, decrement, reset } = useCounter(1);
  const [isDescriptionOpen, toggleDescription] = useToggle();

  return (
    <div>
      <h3>Навушники Sony</h3>
      <button onClick={decrement} disabled={count <= 1}>−</button>
      <span> {count} </span>
      <button onClick={increment}>+</button>
      <button onClick={reset}>Скинути</button>

      <button onClick={toggleDescription}>
        {isDescriptionOpen ? 'Сховати' : 'Показати'} опис
      </button>
      {isDescriptionOpen && <p>Бездротові, шумозаглушення, 30 годин роботи.</p>}
    </div>
  );
}
```

</details>

### Завдання 2. Нотатки з `useLocalStorage<T>` (20 хв)

Створіть `useLocalStorage<T>` і застосунок «Нотатки»: поле + кнопка «Додати», список нотаток з кнопкою видалення. Тип `Note = { id: number; text: string; createdAt: string }`. Після перезавантаження сторінки нотатки зберігаються. Перевірте вміст у DevTools → Application → Local Storage.

<details>
<summary>Рішення</summary>

```tsx
import { useState } from 'react';
import type { FormEvent } from 'react';
import { useLocalStorage } from '../hooks/useLocalStorage';

type Note = { id: number; text: string; createdAt: string };

export function Notes() {
  const [notes, setNotes] = useLocalStorage<Note[]>('notes:list', []);
  const [text, setText] = useState('');

  const handleSubmit = (e: FormEvent<HTMLFormElement>) => {
    e.preventDefault();
    if (!text.trim()) return;
    const note: Note = {
      id: Date.now(),
      text: text.trim(),
      createdAt: new Date().toLocaleString('uk-UA'),
    };
    setNotes((prev) => [note, ...prev]);
    setText('');
  };

  const removeNote = (id: number) => setNotes((prev) => prev.filter((n) => n.id !== id));

  return (
    <div>
      <form onSubmit={handleSubmit}>
        <input value={text} onChange={(e) => setText(e.target.value)} placeholder="Нова нотатка" />
        <button type="submit">Додати</button>
      </form>
      <ul>
        {notes.map((n) => (
          <li key={n.id}>
            {n.text} <small>({n.createdAt})</small>
            <button onClick={() => removeNote(n.id)}>🗑</button>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

</details>

### Завдання 3. Пошук з `useDebounce` + `useFetch` (30 хв)

Напишіть хуки `useDebounce<T>` і `useFetch<T>` (з теорії) та компонент `RecipeSearch`, що шукає рецепти через `https://dummyjson.com/recipes/search?q={query}`. Відповідь має форму `{ recipes: Recipe[] }`, де `Recipe = { id: number; name: string; cuisine: string; image: string }`. Умови:

- запит — лише для ≥ 2 символів і через 400 мс після останньої літери;
- показувати «Шукаємо...», помилку або «Нічого не знайдено»;
- картка рецепта: картинка (ширина 120px), назва, кухня.

Відкрийте вкладку Network і переконайтеся, що під час швидкого введення не відправляються зайві запити.

<details>
<summary>Рішення</summary>

```tsx
import { useState } from 'react';
import { useDebounce } from '../hooks/useDebounce';
import { useFetch } from '../hooks/useFetch';

type Recipe = { id: number; name: string; cuisine: string; image: string };
type RecipesResponse = { recipes: Recipe[] };

export function RecipeSearch() {
  const [query, setQuery] = useState('');
  const debounced = useDebounce(query.trim(), 400);

  const url =
    debounced.length >= 2
      ? `https://dummyjson.com/recipes/search?q=${encodeURIComponent(debounced)}`
      : null;

  const { data, isLoading, error } = useFetch<RecipesResponse>(url);

  return (
    <div>
      <input value={query} onChange={(e) => setQuery(e.target.value)} placeholder="pizza, pasta..." />

      {isLoading && <p>Шукаємо...</p>}
      {error && <p role="alert">Помилка: {error}</p>}
      {url && data && !isLoading && data.recipes.length === 0 && <p>Нічого не знайдено</p>}

      {url && data && (
        <div>
          {data.recipes.map((r) => (
            <article key={r.id}>
              <img src={r.image} alt={r.name} width={120} />
              <h3>{r.name}</h3>
              <p>Кухня: {r.cuisine}</p>
            </article>
          ))}
        </div>
      )}
    </div>
  );
}
```

</details>

## ❌ Типові помилки початківців

| Помилка | Чому це проблема | Як правильно |
|---|---|---|
| Хук в `if`, циклі або після `return` | Порушується порядок хуків, React плутає стани | Усі хуки — на верхньому рівні, до будь-яких умов |
| Назва без `use` (`fetchData` з `useState` всередині) | ESLint не перевіряє правила хуків, читач не розуміє, що це хук | `useFetchData` |
| `use` у назві функції без хуків | Вводить в оману, накладає зайві обмеження | Звичайна назва: `formatPrice` |
| Повернення `[value, setValue]` без `as const` | Тип — масив union-ів, деструктуризовані змінні мають неточні типи | `return [value, setValue] as const` |
| Думають, що хук ділить стан між компонентами | Кожен виклик — окремий стан | Для спільного стану — lifting state up або Context (урок 12) |
| `useLocalStorage` без `try/catch` у `JSON.parse` | Зіпсоване значення ламає весь застосунок | Обгорнути в `try/catch`, повертати `initialValue` |
| `useFetch` без `AbortController` | Race conditions при зміні `url` | Скасовувати запит у cleanup |
| Передають у хук об'єкт, створений у тілі компонента (`useFetch(url, { headers })`) | Новий об'єкт щорендеру → ефект у хуку перезапускається нескінченно | Передавати примітиви або виносити константи за межі компонента |

## 🏠 Домашнє завдання (~4 год)

**Здача через GitHub Pull Request.** Репозиторій `react-custom-hooks`. Усі хуки — у `src/hooks/`, кожен у власному файлі. Кожне завдання — окрема гілка `feature/<назва>` і PR у `main` з описом та прикладом використання хука. Надішліть посилання на репозиторій.

1. **Базовий — `useWindowSize` і `useDocumentTitle` (45 хв).**
   - `useWindowSize()` повертає об'єкт `{ width, height }`.
   - `useDocumentTitle(title: string)` встановлює `document.title`.
   - Демо-компонент показує розмір вікна і пише його в заголовок вкладки.

2. **Середній — `useLocalStorage<T>` + кошик (1 год).** Сторінка з 6 товарами, кнопка «У кошик», лічильник у шапці, сторінка кошика з видаленням. Кошик (`CartItem[]`) зберігається через `useLocalStorage<CartItem[]>('shop:cart', [])`. Після перезавантаження кошик не зникає.

3. **Середній — `useFetch<T>` у двох місцях (1 год).** Використайте **один і той самий** хук для двох різних екранів з [JSONPlaceholder](https://jsonplaceholder.typicode.com/): список постів (`Post[]`) і деталі обраного поста з коментарями (`Comment[]` з `/posts/{id}/comments`). Додайте до хука функцію `refetch()` (підказка: лічильник-стан, що входить у залежності ефекту).

4. **⭐ Просунутий — `useDebounce` + `useOnlineStatus` + тести (1 год 15 хв).**
   - `useOnlineStatus()` повертає `boolean`, підписується на події `online` / `offline` у `window` (з cleanup). Покажіть банер «Ви офлайн 📴» (перевірка: DevTools → Network → Offline).
   - Пошук книг через `https://openlibrary.org/search.json?q={query}&limit=10` з `useDebounce` і `useFetch`.
   - Налаштуйте Vitest і напишіть щонайменше 3 тести через `renderHook` (для `useToggle`/`useCounter`/`useLocalStorage`).

**Критерії оцінювання (100 балів):**

- [ ] 20 — дотримано Rules of Hooks, немає попереджень ESLint
- [ ] 20 — хуки типізовані, generics використано там, де тип даних змінюється (`useLocalStorage<T>`, `useFetch<T>`, `useDebounce<T>`)
- [ ] 15 — обґрунтований вибір tuple `as const` / об'єкта для повернення
- [ ] 15 — ефекти в хуках мають cleanup, `useFetch` скасовує запити
- [ ] 10 — компоненти стали коротшими: логіка — у хуках, у компонентах — лише UI
- [ ] 5 — тести для хуків (для ⭐ завдання)
- [ ] 15 — здача через гілки та PR з описом і прикладом використання

## ❓ Питання для самоперевірки

1. Що таке custom hook? Чим він відрізняється від звичайної функції?
2. Назвіть правила хуків. Чому хуки не можна викликати в `if`?
3. Чи ділять два компоненти, що викликають `useToggle()`, один і той самий стан?
4. Навіщо `as const` у `return [value, toggle] as const`? Який тип буде без нього?
5. Коли хук краще повертає tuple, а коли — об'єкт?
6. Навіщо в `useLocalStorage` використовують функцію в `useState(() => ...)`?
7. Що таке debounce і для чого його використовують у пошуку?
8. Як generic `<T>` допомагає в `useFetch<T>`? Чи перевіряє TypeScript, що сервер повернув саме `T`?
9. Як протестувати хук, якщо його не можна викликати поза компонентом?

<details>
<summary>Відповіді (для викладача)</summary>

1. Функція з назвою `useX`, яка всередині викликає інші хуки (`useState`, `useEffect`...). Звичайна функція не може використовувати хуки.
2. Викликати лише на верхньому рівні; лише з компонентів або custom hooks; назва починається з `use`. React ідентифікує хуки за порядком виклику, умова може змінити порядок між рендерами.
3. Ні, кожен виклик хука створює власний незалежний стан.
4. Щоб TypeScript вивів tuple `readonly [boolean, () => void]`. Без нього — масив `(boolean | (() => void))[]`, і змінні після деструктуризації мають тип union.
5. Tuple — для 2 значень і коли хук викликають кілька разів (зручно перейменовувати). Об'єкт — коли значень 3+ і можна брати лише потрібні за назвою.
6. Lazy initializer: читання `localStorage` і `JSON.parse` виконуються лише один раз при першому рендері, а не при кожному.
7. Відкладене оновлення значення: дія виконується лише через `delay` мс після останньої зміни. У пошуку — щоб не відправляти запит на кожну літеру.
8. Хук один, але тип даних задається при виклику (`useFetch<User[]>`), тож `data` має правильний тип без `any`. TypeScript не перевіряє відповідь під час виконання — це лише твердження.
9. Через `renderHook` з React Testing Library: вона рендерить тестовий компонент, а результат хука доступний у `result.current`; оновлення стану обгортають в `act`.

</details>

## 📚 Корисні ресурси

- [react.dev — Reusing Logic with Custom Hooks](https://react.dev/learn/reusing-logic-with-custom-hooks)
- [react.dev — Rules of Hooks](https://react.dev/reference/rules/rules-of-hooks)
- [TypeScript Handbook — Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html)
- [TypeScript Handbook — const assertions](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-4.html#const-assertions)
- [MDN — Window.localStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage)
- [Testing Library — renderHook](https://testing-library.com/docs/react-testing-library/api#renderhook)
- [Vitest — Getting Started](https://vitest.dev/guide/)
- [DummyJSON — тестовий API](https://dummyjson.com/docs)

**Наступний урок:** [12-typing-react-components.md](12-typing-react-components.md) — Типізація React-компонентів поглиблено + Context
