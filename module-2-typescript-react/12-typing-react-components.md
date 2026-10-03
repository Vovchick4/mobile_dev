# Урок 12. Типізація React-компонентів поглиблено + Context

> **Модуль 2. TypeScript та Основи React** · Аудиторно: 2 год · Самостійно: 4 год

## 🎯 Мета уроку

Навчитися писати перевикористовувані, «бібліотечні» компоненти з точними типами: розширювати нативні HTML-елементи, створювати generic-компоненти і props-варіанти через discriminated unions. Познайомитися з `useReducer` і Context, щоб передавати дані глибоко без prop drilling.

**Після уроку студент зможе:**

- розширювати props нативних елементів через `ComponentProps` / `ComponentPropsWithoutRef`;
- типізувати обробники подій, що передаються як props (`MouseEventHandler`, власні callback-и);
- створювати generic-компоненти на кшталт `List<T>`;
- описувати взаємовиключні props через discriminated union;
- типізувати `useReducer` (state + union дій);
- створювати типізований Context із власним провайдером і хуком `useX()`.

## 📋 Передумови

- Уроки 02–04: union, intersection, literal types, narrowing, generics, `Omit`/`Pick`.
- Уроки 06–08: props, `children`, події, lifting state up.
- Урок 10: `ref` як prop у React 19.
- Урок 11: custom hooks.

## ⏱ План заняття (для викладача)

| Час | Етап | Що робимо |
|---|---|---|
| 0:00–0:10 | Розминка | Показуємо `Button`, що приймає лише `onClick` і `label` — «а як передати `disabled`, `type`, `aria-label`?» |
| 0:10–0:30 | Теорія 1 | `ComponentProps`, `children`, типи обробників, generic-компоненти, discriminated union props |
| 0:30–0:50 | Практика 1 | UI-кіт: `Button`, `TextField`, generic `List<T>` |
| 0:50–1:00 | Перерва | — |
| 1:00–1:25 | Теорія 2 | `useReducer` з типами; prop drilling; `createContext` + провайдер + хук |
| 1:25–1:50 | Практика 2 | Кошик на `useReducer` + `CartContext` |
| 1:50–2:00 | Підсумки | Типові помилки, питання, ДЗ через PR |

## 📖 Теорія

### 1. Розширюємо нативні елементи: `ComponentProps`

Наш `Button` має підтримувати **все**, що вміє звичайний `<button>`: `type`, `disabled`, `onClick`, `aria-label`, `className`... Описувати це вручну — десятки рядків. TypeScript уже знає всі атрибути — беремо їх через `ComponentProps<'button'>`:

```tsx
// src/components/ui/Button.tsx
import type { ComponentProps } from 'react';

type ButtonProps = ComponentProps<'button'> & {
  variant?: 'primary' | 'secondary' | 'danger'; // наш власний prop
};

export function Button({ variant = 'primary', className = '', ...rest }: ButtonProps) {
  // ...rest містить усі інші нативні атрибути (onClick, disabled, children, type...)
  return <button className={`btn btn--${variant} ${className}`} {...rest} />;
}
```

```tsx
<Button onClick={() => alert('Збережено')}>Зберегти</Button>
<Button variant="danger" type="submit" disabled>Видалити</Button>
<Button aria-label="Закрити">✕</Button>
<Button variant="green">?</Button>
// ❌ Type '"green"' is not assignable to type '"primary" | "secondary" | "danger" | undefined'
```

Варіанти утиліти:

| Утиліта | Що дає | Коли використовувати |
|---|---|---|
| `ComponentProps<'input'>` | Усі props `<input>`, **включно з `ref`** (у React 19 ref — звичайний prop) | Обгортка, яка має пропускати ref до DOM-елемента |
| `ComponentPropsWithoutRef<'input'>` | Усі props без `ref` | Компонент, якому ref не потрібен або він сам керує ref |
| `ComponentProps<typeof Button>` | Props **іншого компонента** | Хочемо розширити чи перевикористати props готового компонента |

Якщо наш prop конфліктує з нативним — прибираємо нативний через `Omit`:

```tsx
import type { ComponentProps } from 'react';

// у <input> вже є size?: number; ми хочемо свій size: 'sm' | 'lg'
type TextFieldProps = Omit<ComponentProps<'input'>, 'size'> & {
  label: string;
  error?: string;
  size?: 'sm' | 'lg';
};

export function TextField({ label, error, size = 'sm', id, ...rest }: TextFieldProps) {
  const inputId = id ?? label.toLowerCase().replace(/\s+/g, '-');
  return (
    <div className={`field field--${size}`}>
      <label htmlFor={inputId}>{label}</label>
      <input id={inputId} aria-invalid={Boolean(error)} {...rest} />
      {error && <p className="field__error">{error}</p>}
    </div>
  );
}
```

```tsx
// ref, value, onChange, type, placeholder — усе працює «з коробки»
<TextField label="Email" type="email" value={email} onChange={(e) => setEmail(e.target.value)} />
```

> 💡 Тепер `TextField` можна використати в будь-якій формі з уроку 08, а `ref` з уроку 10 потрапить прямо на `<input>` через `...rest`.

### 2. `children` і `ReactNode`

```tsx
import type { ReactNode } from 'react';

type CardProps = {
  title: string;
  children: ReactNode; // будь-що, що може відрендерити React: текст, JSX, масив, null
  footer?: ReactNode;
};

export function Card({ title, children, footer }: CardProps) {
  return (
    <section className="card">
      <h2>{title}</h2>
      <div>{children}</div>
      {footer && <footer>{footer}</footer>}
    </section>
  );
}
```

> 💡 Альтернатива — `PropsWithChildren<{ title: string }>`. Обидва варіанти коректні; явне `children: ReactNode` наочніше показує, чи обов'язкові діти.

### 3. Обробники подій як props

Для власних callback-ів описуємо **що** передаємо батькові, а не DOM-подію:

```tsx
type ProductCardProps = {
  id: number;
  title: string;
  onAddToCart: (id: number) => void;          // батько отримує id, а не подію
  onFavoriteChange?: (isFavorite: boolean) => void; // необов'язковий callback
};
```

Якщо ж prop — це «справжній» DOM-обробник, використовуйте готові типи React:

```tsx
import type { ChangeEventHandler, MouseEventHandler } from 'react';

type SearchProps = {
  value: string;
  onChange: ChangeEventHandler<HTMLInputElement>;   // = (e: ChangeEvent<HTMLInputElement>) => void
  onClear: MouseEventHandler<HTMLButtonElement>;    // = (e: MouseEvent<HTMLButtonElement>) => void
};

export function Search({ value, onChange, onClear }: SearchProps) {
  return (
    <div>
      <input value={value} onChange={onChange} />
      <button onClick={onClear}>✕</button>
    </div>
  );
}
```

> 💡 Ще один трюк: `ComponentProps<'input'>['onChange']` — «візьми тип `onChange` з props input-а».

### 4. Generic-компоненти: `List<T>`

Компонент `List` має вміти показувати і користувачів, і товари, і задачі — при цьому знати точний тип елемента в `renderItem`. Робимо компонент generic (урок 04):

```tsx
// src/components/ui/List.tsx
import type { ReactNode } from 'react';

type ListProps<T> = {
  items: T[];
  renderItem: (item: T) => ReactNode;
  getKey: (item: T) => string | number;
  emptyText?: string;
};

export function List<T>({ items, renderItem, getKey, emptyText = 'Список порожній' }: ListProps<T>) {
  if (items.length === 0) return <p>{emptyText}</p>;
  return (
    <ul>
      {items.map((item) => (
        <li key={getKey(item)}>{renderItem(item)}</li>
      ))}
    </ul>
  );
}
```

```tsx
type User = { id: number; name: string; email: string };
type Product = { sku: string; title: string; price: number };

const users: User[] = [{ id: 1, name: 'Оля', email: 'olia@mail.com' }];
const products: Product[] = [{ sku: 'A-1', title: 'Чашка', price: 150 }];

<List items={users} getKey={(u) => u.id} renderItem={(u) => <b>{u.name}</b>} />
// T = User — TypeScript вивів сам, у renderItem `u` має тип User

<List items={products} getKey={(p) => p.sku} renderItem={(p) => `${p.title}: ${p.price} грн`} />
// T = Product

<List items={products} getKey={(p) => p.id} renderItem={(p) => p.title} />
// ❌ Property 'id' does not exist on type 'Product'
```

> ⚠️ У файлах `.tsx` generic **стрілкова** функція пишеться як `<T,>(props: ListProps<T>) => ...` (з комою), інакше `<T>` сприймається як JSX-тег. З `function` такої проблеми немає.

Ще один приклад — `Select`, що працює з union-літералами:

```tsx
type SelectProps<T extends string> = {
  value: T;
  options: readonly T[];
  onChange: (value: T) => void;
};

export function Select<T extends string>({ value, options, onChange }: SelectProps<T>) {
  return (
    <select value={value} onChange={(e) => onChange(e.target.value as T)}>
      {options.map((o) => (
        <option key={o} value={o}>{o}</option>
      ))}
    </select>
  );
}

// const sortOptions = ['price', 'rating', 'new'] as const;
// <Select value={sort} options={sortOptions} onChange={setSort} />  → sort: 'price' | 'rating' | 'new'
```

### 5. Discriminated union props — взаємовиключні варіанти

Компонент `Avatar` показує або картинку, або ініціали. Якщо зробити всі props необов'язковими, можна передати «нічого» або «все одразу»:

```tsx
// ❌ Погано: незрозуміло, що обов'язкове
type BadAvatarProps = { src?: string; alt?: string; name?: string };
```

Описуємо варіанти через спільне поле-«дискримінатор» (урок 02):

```tsx
type AvatarProps =
  | { variant: 'image'; src: string; alt: string }
  | { variant: 'initials'; name: string };

export function Avatar(props: AvatarProps) {
  // НЕ деструктуруємо одразу — narrowing працює через props.variant
  if (props.variant === 'image') {
    return <img className="avatar" src={props.src} alt={props.alt} />;
  }
  const initials = props.name
    .split(' ')
    .map((part) => part[0])
    .join('')
    .toUpperCase();
  return <span className="avatar">{initials}</span>;
}
```

```tsx
<Avatar variant="image" src="/olia.jpg" alt="Оля" />   // ✅
<Avatar variant="initials" name="Олена Коваль" />       // ✅ показує "ОК"
<Avatar variant="image" name="Оля" />
// ❌ Property 'src' is missing ... ; 'name' does not exist in type '{ variant: "image"; ... }'
```

Типова задача на співбесіді — «кнопка або посилання»:

```tsx
type ActionProps =
  | { kind: 'button'; onClick: () => void; label: string }
  | { kind: 'link'; href: string; label: string };

export function Action(props: ActionProps) {
  return props.kind === 'link'
    ? <a href={props.href}>{props.label}</a>
    : <button onClick={props.onClick}>{props.label}</button>;
}
```

### 6. `useReducer` з типами (коротко)

Коли стан складний і має багато способів змінитися (кошик: додати, видалити, змінити кількість, очистити), логіку зручно зібрати в одну функцію — **reducer**: `(state, action) => newState`.

**Аналогія:** каса в магазині. Ви не змінюєте баланс самі, а подаєте «чек» (action) з типом операції. Каса (reducer) за правилами рахує новий баланс.

```tsx
import { useReducer } from 'react';

type CartItem = { id: number; title: string; price: number; qty: number };
type CartState = { items: CartItem[] };

// union дій: кожна дія — свій набір даних (discriminated union за полем type)
type CartAction =
  | { type: 'added'; item: Omit<CartItem, 'qty'> }
  | { type: 'removed'; id: number }
  | { type: 'qtyChanged'; id: number; qty: number }
  | { type: 'cleared' };

function cartReducer(state: CartState, action: CartAction): CartState {
  switch (action.type) {
    case 'added': {
      const existing = state.items.find((i) => i.id === action.item.id);
      if (existing) {
        return {
          items: state.items.map((i) => (i.id === action.item.id ? { ...i, qty: i.qty + 1 } : i)),
        };
      }
      return { items: [...state.items, { ...action.item, qty: 1 }] };
    }
    case 'removed':
      return { items: state.items.filter((i) => i.id !== action.id) };
    case 'qtyChanged':
      return {
        items: state.items.map((i) => (i.id === action.id ? { ...i, qty: Math.max(1, action.qty) } : i)),
      };
    case 'cleared':
      return { items: [] };
  }
}

export function MiniCart() {
  const [state, dispatch] = useReducer(cartReducer, { items: [] });
  const total = state.items.reduce((sum, i) => sum + i.price * i.qty, 0);

  return (
    <div>
      <button onClick={() => dispatch({ type: 'added', item: { id: 1, title: 'Чашка', price: 150 } })}>
        + Чашка
      </button>
      <button onClick={() => dispatch({ type: 'cleared' })}>Очистити</button>
      <p>Товарів: {state.items.length}, сума: {total} грн</p>
    </div>
  );
}
// dispatch({ type: 'removed' })  ❌ Property 'id' is missing — TS не дасть забути дані дії
```

> 💡 Оскільки `switch` перебирає **всі** варіанти `CartAction`, TypeScript знає, що функція завжди повертає `CartState`. Додасте нову дію і забудете `case` — отримаєте помилку компіляції.

### 7. Prop drilling і Context

Дані про користувача потрібні в `Header`, `ProfilePage`, `CommentForm`... Якщо передавати їх через props через 4–5 рівнів компонентів, які самі ці дані не використовують, — це **prop drilling** («просвердлювання»).

```
App (user) → Layout (user) → Sidebar (user) → Menu (user) → UserBadge (user)  😩
```

**Context** — «радіостанція»: провайдер транслює значення, а будь-який компонент нижче по дереву «налаштовується на хвилю» через `useContext` — без проміжних props.

Типізований Context у 3 кроки:

```tsx
// src/context/AuthContext.tsx
import { createContext, useContext, useState } from 'react';
import type { ReactNode } from 'react';

type User = { id: number; name: string };

type AuthContextValue = {
  user: User | null;
  login: (name: string) => void;
  logout: () => void;
};

// 1. Створюємо контекст. null — «провайдера ще немає»
const AuthContext = createContext<AuthContextValue | null>(null);

// 2. Власний провайдер: зберігає стан і передає його вниз
export function AuthProvider({ children }: { children: ReactNode }) {
  const [user, setUser] = useState<User | null>(null);

  const value: AuthContextValue = {
    user,
    login: (name) => setUser({ id: Date.now(), name }),
    logout: () => setUser(null),
  };

  // React 19: сам контекст є провайдером (раніше — <AuthContext.Provider value={...}>)
  return <AuthContext value={value}>{children}</AuthContext>;
}

// 3. Власний хук: перевіряє, що ми всередині провайдера, і прибирає null з типу
export function useAuth(): AuthContextValue {
  const context = useContext(AuthContext);
  if (!context) {
    throw new Error('useAuth must be used inside <AuthProvider>');
  }
  return context;
}
```

```tsx
// src/main.tsx — обгортаємо застосунок
createRoot(document.getElementById('root')!).render(
  <StrictMode>
    <AuthProvider>
      <App />
    </AuthProvider>
  </StrictMode>,
);
```

```tsx
// будь-який компонент на будь-якій глибині
import { useAuth } from '../context/AuthContext';

export function UserBadge() {
  const { user, login, logout } = useAuth(); // жодних props!

  if (!user) return <button onClick={() => login('Оля')}>Увійти</button>;
  return (
    <span>
      👤 {user.name} <button onClick={logout}>Вийти</button>
    </span>
  );
}
```

Чому власний хук `useAuth`, а не `useContext(AuthContext)` всюди?

- без перевірки тип був би `AuthContextValue | null` — довелося б писати `?.` у кожному компоненті;
- якщо хтось забуде провайдер, помилка буде зрозумілою, а не «cannot read properties of null»;
- сам `AuthContext` можна не експортувати — доступ лише через хук.

> 💡 ESLint-правило `react-refresh/only-export-components` у шаблоні Vite може попереджати, що файл експортує і компонент, і хук. Це впливає лише на гаряче перезавантаження під час розробки. Можна винести `useAuth` в окремий файл `useAuth.ts`, а контекст — у `authContext.ts`.

> ⚠️ Context — не заміна всім props. Використовуйте його для «глобальних» даних: поточний користувач, тема, мова, кошик. Для даних, потрібних 1–2 рівням нижче, звичайні props простіші й наочніші. Кожна зміна `value` перерендерює всіх споживачів контексту.

> 💡 У React 19 є також функція `use(Context)` — аналог `useContext`, який, на відміну від хуків, можна викликати в умовах. Для початку достатньо `useContext`.

## 🛠 Практика в класі

### Завдання 1. Міні UI-кіт (20 хв)

У папці `src/components/ui/` створіть:

1. `Button` — розширює `ComponentProps<'button'>`, prop `variant: 'primary' | 'ghost'`, prop `isLoading?: boolean` (коли `true` — кнопка `disabled` і показує «⏳»).
2. `Badge` — discriminated union: `{ type: 'count'; value: number }` (показує число, `99+` якщо більше 99) або `{ type: 'dot' }` (червона крапка).
3. `List<T>` з теорії. Використайте його для списку 3 товарів, у `renderItem` додайте `Button` «У кошик».

<details>
<summary>Рішення</summary>

```tsx
// src/components/ui/Button.tsx
import type { ComponentProps } from 'react';

type ButtonProps = ComponentProps<'button'> & {
  variant?: 'primary' | 'ghost';
  isLoading?: boolean;
};

export function Button({ variant = 'primary', isLoading = false, disabled, children, ...rest }: ButtonProps) {
  return (
    <button className={`btn btn--${variant}`} disabled={disabled || isLoading} {...rest}>
      {isLoading ? '⏳' : children}
    </button>
  );
}
```

```tsx
// src/components/ui/Badge.tsx
type BadgeProps = { type: 'count'; value: number } | { type: 'dot' };

export function Badge(props: BadgeProps) {
  if (props.type === 'dot') return <span className="badge badge--dot" aria-label="Нове" />;
  return <span className="badge">{props.value > 99 ? '99+' : props.value}</span>;
}
```

```tsx
// src/App.tsx
import { Button } from './components/ui/Button';
import { Badge } from './components/ui/Badge';
import { List } from './components/ui/List';

type Product = { id: number; title: string; price: number };

const products: Product[] = [
  { id: 1, title: 'Чашка', price: 150 },
  { id: 2, title: 'Футболка', price: 450 },
  { id: 3, title: 'Блокнот', price: 90 },
];

export default function App() {
  return (
    <>
      <h1>Магазин <Badge type="count" value={120} /> <Badge type="dot" /></h1>
      <List
        items={products}
        getKey={(p) => p.id}
        renderItem={(p) => (
          <>
            {p.title} — {p.price} грн{' '}
            <Button variant="ghost" onClick={() => console.log('Додано', p.id)}>У кошик</Button>
          </>
        )}
      />
    </>
  );
}
```

</details>

### Завдання 2. Кошик: `useReducer` + Context (30 хв)

Об'єднайте `cartReducer` з теорії і Context:

- `CartProvider` зберігає стан через `useReducer` і передає в контекст `{ items, totalCount, totalPrice, addItem, removeItem, clear }`;
- хук `useCart()` кидає помилку поза провайдером;
- `Header` показує «🛒 {totalCount}», `ProductList` додає товари, `CartPanel` показує список із кнопкою видалення і суму. Жоден з цих компонентів не отримує кошик через props.

<details>
<summary>Рішення</summary>

```tsx
// src/context/CartContext.tsx
import { createContext, useContext, useReducer } from 'react';
import type { ReactNode } from 'react';

type CartItem = { id: number; title: string; price: number; qty: number };
type NewItem = Omit<CartItem, 'qty'>;

type CartAction =
  | { type: 'added'; item: NewItem }
  | { type: 'removed'; id: number }
  | { type: 'cleared' };

function cartReducer(items: CartItem[], action: CartAction): CartItem[] {
  switch (action.type) {
    case 'added':
      return items.some((i) => i.id === action.item.id)
        ? items.map((i) => (i.id === action.item.id ? { ...i, qty: i.qty + 1 } : i))
        : [...items, { ...action.item, qty: 1 }];
    case 'removed':
      return items.filter((i) => i.id !== action.id);
    case 'cleared':
      return [];
  }
}

type CartContextValue = {
  items: CartItem[];
  totalCount: number;
  totalPrice: number;
  addItem: (item: NewItem) => void;
  removeItem: (id: number) => void;
  clear: () => void;
};

const CartContext = createContext<CartContextValue | null>(null);

export function CartProvider({ children }: { children: ReactNode }) {
  const [items, dispatch] = useReducer(cartReducer, []);

  const value: CartContextValue = {
    items,
    totalCount: items.reduce((sum, i) => sum + i.qty, 0),
    totalPrice: items.reduce((sum, i) => sum + i.qty * i.price, 0),
    addItem: (item) => dispatch({ type: 'added', item }),
    removeItem: (id) => dispatch({ type: 'removed', id }),
    clear: () => dispatch({ type: 'cleared' }),
  };

  return <CartContext value={value}>{children}</CartContext>;
}

export function useCart(): CartContextValue {
  const ctx = useContext(CartContext);
  if (!ctx) throw new Error('useCart must be used inside <CartProvider>');
  return ctx;
}
```

```tsx
// src/App.tsx
import { CartProvider, useCart } from './context/CartContext';

const products = [
  { id: 1, title: 'Чашка', price: 150 },
  { id: 2, title: 'Футболка', price: 450 },
];

function Header() {
  const { totalCount } = useCart();
  return <header>🛒 {totalCount}</header>;
}

function ProductList() {
  const { addItem } = useCart();
  return (
    <ul>
      {products.map((p) => (
        <li key={p.id}>
          {p.title} — {p.price} грн <button onClick={() => addItem(p)}>У кошик</button>
        </li>
      ))}
    </ul>
  );
}

function CartPanel() {
  const { items, totalPrice, removeItem, clear } = useCart();
  if (items.length === 0) return <p>Кошик порожній</p>;
  return (
    <aside>
      {items.map((i) => (
        <p key={i.id}>
          {i.title} × {i.qty} <button onClick={() => removeItem(i.id)}>🗑</button>
        </p>
      ))}
      <b>Разом: {totalPrice} грн</b> <button onClick={clear}>Очистити</button>
    </aside>
  );
}

export default function App() {
  return (
    <CartProvider>
      <Header />
      <ProductList />
      <CartPanel />
    </CartProvider>
  );
}
```

</details>

## ❌ Типові помилки початківців

| Помилка | Чому це проблема | Як правильно |
|---|---|---|
| Вручну перелічують `onClick`, `disabled`, `type`... для обгортки `<button>` | Багато коду, завжди чогось бракує | `ComponentProps<'button'> & { ... }` + `...rest` |
| Свій prop конфліктує з нативним (`size`) | Помилка несумісності типів | `Omit<ComponentProps<'input'>, 'size'>` |
| `items: any[]` у списку | Втрачаються типи в `renderItem` | Generic-компонент `List<T>` |
| `<T>` у стрілковій функції в `.tsx` | Парсер вважає це JSX-тегом | `<T,>` або `function List<T>()` |
| Деструктуризація discriminated union props у параметрах | Narrowing перестає працювати між змінними | Спершу перевірити `props.variant`, потім читати поля |
| Усі props необов'язкові замість union | Можна передати неможливу комбінацію | Discriminated union |
| `createContext<User>({} as User)` | Обман типів: поза провайдером отримаємо порожній об'єкт | `createContext<T \| null>(null)` + хук з перевіркою |
| Забули обгорнути застосунок у провайдер | `useContext` повертає `null` | Провайдер у `main.tsx` / `App.tsx`; хук кидає зрозумілу помилку |
| Мутація стану в reducer (`state.items.push(...)`) | React не бачить змін | Повертати новий об'єкт/масив |
| Context для всього підряд | Зайві перерендери, складно відстежити дані | Context — для глобальних даних; локальне — через props/state |

## 🏠 Домашнє завдання (~4 год)

**Здача через GitHub Pull Request.** Репозиторій `react-typed-components`. Структура: `src/components/ui/` для UI-кіту, `src/context/` для контекстів. Кожне завдання — гілка `feature/...` і PR з описом. Попросіть одногрупника залишити review хоча б в одному PR (і зробіть review для нього).

1. **Базовий — UI-кіт (1 год).** Компоненти `Button` (variants `primary`/`secondary`/`danger`, sizes `sm`/`md`/`lg`, `isLoading`), `TextField` (label, error, усі props `<input>`, `ref` як prop), `Card` (`title`, `children`, необов'язковий `footer: ReactNode`). Сторінка-демо зі всіма варіантами.

2. **Середній — `Alert` на discriminated union (45 хв).** Варіанти: `{ type: 'success'; message: string }`, `{ type: 'error'; message: string; onRetry: () => void }` (кнопка «Повторити»), `{ type: 'info'; message: string; link: { href: string; text: string } }`. Компілятор не має дозволяти `onRetry` для `success`.

3. **Середній — generic `DataTable<T>` (1 год).** Props: `rows: T[]`, `columns: { key: keyof T; header: string }[]`, `getRowKey: (row: T) => string | number`. Клік на заголовок сортує за колонкою (за зростанням/спаданням). Перевірте на двох різних типах даних (користувачі та товари).

4. **⭐ Просунутий — `ThemeContext` + `LanguageContext` (1 год 15 хв).**
   - `ThemeProvider` / `useTheme()` — `'light' | 'dark'`, зберігання через `useLocalStorage` з уроку 11, клас теми на `<body>` через `useEffect`.
   - `LanguageProvider` / `useTranslation()` — мови `'uk' | 'en'`, словник `Record<Lang, Record<TranslationKey, string>>`, функція `t(key: TranslationKey)`. Неіснуючий ключ — помилка компіляції.
   - Перемикачі теми й мови в `Header`, тексти на сторінці перекладаються.

**Критерії оцінювання (100 балів):**

- [ ] 20 — UI-компоненти розширюють нативні props (`ComponentProps`), `...rest` передається на DOM-елемент
- [ ] 20 — discriminated union props: неможливі комбінації не компілюються
- [ ] 15 — generic-компонент коректно виводить `T`, немає `any`
- [ ] 20 — Context: `createContext<T | null>(null)`, власний провайдер і хук із перевіркою
- [ ] 5 — `useReducer`/reducer-и не мутують стан, дії типізовані union-ом
- [ ] 20 — PR-и з описом, хоча б одне review від одногрупника, виправлення за коментарями

## ❓ Питання для самоперевірки

1. Навіщо `ComponentProps<'button'>`? Чим він відрізняється від `ComponentPropsWithoutRef<'button'>`?
2. Як додати власний prop `size`, якщо такий уже є в `<input>`?
3. Який тип має `children`, якщо компонент приймає будь-який JSX?
4. Чим `onAddToCart: (id: number) => void` відрізняється від `onClick: MouseEventHandler<HTMLButtonElement>`? Коли що використовувати?
5. Що таке generic-компонент? Як TypeScript дізнається, чим є `T` у `<List items={users} ... />`?
6. Навіщо discriminated union у props? Чому не варто одразу деструктуризувати такі props?
7. Що таке reducer і action? Чому дії зручно описувати union-типом?
8. Що таке prop drilling і як Context допомагає його уникнути?
9. Чому контекст створюють як `createContext<T | null>(null)` і додають хук `useX()` з перевіркою?
10. Як у React 19 змінився синтаксис провайдера контексту?

<details>
<summary>Відповіді (для викладача)</summary>

1. Дає всі нативні атрибути кнопки, щоб наша обгортка підтримувала `type`, `disabled`, `aria-*` тощо. `ComponentProps` включає `ref` (у React 19 — звичайний prop), `WithoutRef` — без нього.
2. `Omit<ComponentProps<'input'>, 'size'> & { size?: 'sm' | 'lg' }`.
3. `ReactNode`.
4. Перший — власний callback, що передає батькові потрібні дані (id). Другий — DOM-обробник, що отримує подію. Власні callback-и — для бізнес-логіки; DOM-типи — коли prop просто «прокидається» на елемент.
5. Компонент з параметром типу (`function List<T>(props: ListProps<T>)`), що працює з різними типами даних. `T` виводиться з переданих props (`items: User[]` → `T = User`).
6. Щоб описати взаємовиключні варіанти props і не допустити неможливих комбінацій. Після деструктуризації змінні вже не пов'язані з дискримінатором, і TypeScript не може звузити тип.
7. Reducer — чиста функція `(state, action) => newState`; action — об'єкт, що описує подію (`{ type: 'added', item }`). Union-тип гарантує, що кожна дія має свої обов'язкові дані, а `switch` перевіряє всі варіанти.
8. Передача props через багато проміжних компонентів, яким вони не потрібні. Context дає компонентам на будь-якій глибині прочитати значення напряму через `useContext`.
9. `null` чесно позначає «немає провайдера»; хук перевіряє це, кидає зрозумілу помилку і повертає тип без `null`, тож у компонентах не потрібні перевірки.
10. Можна писати `<MyContext value={...}>` замість `<MyContext.Provider value={...}>` (старий синтаксис ще працює, але вважається legacy).

</details>

## 📚 Корисні ресурси

- [react.dev — Using TypeScript](https://react.dev/learn/typescript)
- [react.dev — Passing Data Deeply with Context](https://react.dev/learn/passing-data-deeply-with-context)
- [react.dev — Scaling Up with Reducer and Context](https://react.dev/learn/scaling-up-with-reducer-and-context)
- [react.dev — useReducer](https://react.dev/reference/react/useReducer)
- [react.dev — createContext](https://react.dev/reference/react/createContext)
- [React TypeScript Cheatsheet](https://react-typescript-cheatsheet.netlify.app/)
- [TypeScript Handbook — Narrowing (discriminated unions)](https://www.typescriptlang.org/docs/handbook/2/narrowing.html#discriminated-unions)

**Наступний урок:** [13-project-structure-teamwork.md](13-project-structure-teamwork.md) — Структура проєкту, ESLint/Prettier, дебаг, code review
