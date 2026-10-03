# Урок 06. Компоненти та props, списки, key

> **Модуль 2. TypeScript та Основи React** · Аудиторно: 2 год · Самостійно: 4 год

## 🎯 Мета уроку

Навчитися робити компоненти перевикористовуваними: передавати в них дані через типізовані props, вкладати вміст через `children`, рендерити списки з даних і організовувати компоненти в окремих файлах.

**Після уроку студент зможе:**

- передавати дані в компонент через props і типізувати їх через `interface` / `type`;
- задавати значення за замовчуванням через деструктуризацію;
- використовувати `children: ReactNode` для компонентів-обгорток і будувати UI композицією;
- рендерити масиви даних через `map` з правильним `key`;
- розбивати застосунок на файли: компоненти, типи, дані.

## 📋 Передумови

- Урок 05: Vite-проєкт, JSX, function components, умовний рендеринг.
- Уроки 02 і 04: `interface`/`type`, optional-поля, union/literal types, `Pick`/`Omit`.
- Методи масивів `map`, `filter` (Модуль 1, урок 07), деструктуризація (урок 08), ES modules (урок 05).

## ⏱ План заняття (для викладача)

| Час | Етап | Що робимо |
|---|---|---|
| 0:00–0:10 | Розминка | Перевірка ДЗ; проблема: 3 однакові картки товару з копіпастом |
| 0:10–0:35 | Теорія + live coding | Props як аргументи функції, типізація, default values, read-only |
| 0:35–0:50 | Теорія + live coding | `children: ReactNode`, композиція компонентів |
| 0:50–1:10 | Теорія + live coding | Списки через `map`, `key`, `filter` + `map` |
| 1:10–1:20 | Live coding | Розбиття на файли: `components/`, `types.ts`, `data/` |
| 1:20–1:55 | Практика в класі | Завдання 1–3 |
| 1:55–2:00 | Підсумок | Питання, ДЗ |

## 📖 Теорія

### Компонент — це функція, props — її аргументи

В уроці 05 компоненти брали дані з констант, тому кожен міг показати лише одне. Щоб зробити компонент **перевикористовуваним**, дані передають ззовні — через **props** (від *properties*, «властивості»).

```tsx
// Без props — три копії однієї розмітки 😩
function CupCard() {
  return <div className="card"><h3>Чашка</h3><p>150 грн</p></div>;
}
function ShirtCard() {
  return <div className="card"><h3>Футболка</h3><p>450 грн</p></div>;
}
```

```tsx
// З props — один компонент, різні дані 🎉
interface ProductCardProps {
  title: string;
  price: number;
}

function ProductCard(props: ProductCardProps) {
  return (
    <div className="card">
      <h3>{props.title}</h3>
      <p>{props.price} грн</p>
    </div>
  );
}

function App() {
  return (
    <main>
      <ProductCard title="Чашка" price={150} />
      <ProductCard title="Футболка" price={450} />
      <ProductCard title="Рюкзак" price={1200} />
    </main>
  );
}
```

> 💡 **Аналогія.** Компонент — як форма для печива, а props — тісто і посипка. Форма одна, а печиво різне.

Як це працює: React збирає всі атрибути тега в **один об'єкт** і передає його функції першим аргументом:

```tsx
<ProductCard title="Чашка" price={150} />
// React викликає приблизно так: ProductCard({ title: "Чашка", price: 150 })
```

### Деструктуризація props

Майже завжди props одразу деструктуризують — так коротше і видно, які props використовує компонент:

```tsx
function ProductCard({ title, price }: ProductCardProps) {
  return (
    <div className="card">
      <h3>{title}</h3>
      <p>{price} грн</p>
    </div>
  );
}
```

### Типізація props: TypeScript на сторожі

Тип props описують через `interface` або `type` (оберіть один стиль для проєкту). Назва — `ComponentNameProps`.

```tsx
type BadgeVariant = "success" | "warning" | "danger";

interface BadgeProps {
  label: string;
  variant: BadgeVariant;  // literal union — лише дозволені значення
  count?: number;         // optional prop
}

function Badge({ label, variant, count }: BadgeProps) {
  return (
    <span className={`badge badge-${variant}`}>
      {label}
      {count !== undefined && ` (${count})`}
    </span>
  );
}
```

TS перевіряє кожне використання:

```tsx
<Badge label="Новинка" variant="success" />            // ✅
<Badge label="Мало" variant="warning" count={3} />     // ✅
<Badge variant="danger" />
// ❌ Error: Property 'label' is missing in type '{ variant: "danger"; }' but required in type 'BadgeProps'.
<Badge label="Знижка" variant="red" />
// ❌ Error: Type '"red"' is not assignable to type 'BadgeVariant'.
<Badge label="Хіт" variant="success" count="5" />
// ❌ Error: Type 'string' is not assignable to type 'number'.
```

А у VS Code при наборі `<Badge ` з'являється автодоповнення всіх props.

#### Як передавати різні типи значень

```tsx
<UserCard
  name="Олена"                        // рядок — у лапках
  age={21}                            // число — у {}
  isOnline={true}                     // boolean
  isVerified                          // скорочення для isVerified={true}
  skills={["React", "TypeScript"]}    // масив
  address={{ city: "Київ", street: "Хрещатик, 1" }} // об'єкт — подвійні {}
/>
```

```tsx
interface UserCardProps {
  name: string;
  age: number;
  isOnline: boolean;
  isVerified?: boolean;
  skills: string[];
  address: { city: string; street: string };
}
```

> ⚠️ `age="21"` передасть **рядок**, а не число — TS одразу покаже помилку. Числа, boolean, масиви й об'єкти завжди передавайте в `{}`.

Якщо тип даних уже є (наприклад, `Product` з API), не дублюйте поля — передайте об'єкт цілком або використайте utility types з уроку 04:

```tsx
interface Product {
  id: number;
  title: string;
  price: number;
  description: string;
  imageUrl: string;
}

// Варіант 1: передаємо весь об'єкт
interface ProductCardProps {
  product: Product;
}
// <ProductCard product={cup} />

// Варіант 2: беремо лише потрібні поля
type ProductPreviewProps = Pick<Product, "title" | "price" | "imageUrl">;
// <ProductPreview title={cup.title} price={cup.price} imageUrl={cup.imageUrl} />
// або коротше через spread: <ProductPreview {...cup} />
```

### Значення за замовчуванням

Для optional props значення за замовчуванням задають прямо в деструктуризації:

```tsx
interface ButtonProps {
  label: string;
  variant?: "primary" | "secondary";
  size?: "sm" | "md" | "lg";
  disabled?: boolean;
}

function Button({ label, variant = "primary", size = "md", disabled = false }: ButtonProps) {
  return (
    <button className={`btn btn-${variant} btn-${size}`} disabled={disabled}>
      {label}
    </button>
  );
}

<Button label="Купити" />                          // primary, md
<Button label="Скасувати" variant="secondary" size="sm" />
<Button label="Немає в наявності" disabled />
```

### Props — лише для читання

Компонент **не повинен змінювати** свої props. Вони належать батьківському компоненту.

```tsx
function PriceTag({ price }: { price: number }) {
  price = price * 0.9; // ❌ Погано: так не можна (навіть якщо TS дозволить)
  return <span>{price}</span>;
}

function PriceTagGood({ price }: { price: number }) {
  const discounted = price * 0.9; // ✅ створюємо нову змінну
  return <span>{discounted.toFixed(2)} грн</span>;
}
```

> 💡 Компоненти мають бути **чистими функціями**: однакові props → однаковий результат. Щоб дані змінювалися з часом (кліки, введення), потрібен **state** — тема уроку 07.

### `children` — вміст між тегами

Як у HTML можна вкласти елементи в `<div>`, так і у ваш компонент можна вкласти JSX. Він потрапить у спеціальний prop **`children`**.

```tsx
import type { ReactNode } from "react";

interface CardProps {
  title: string;
  children: ReactNode; // будь-що, що React вміє відрендерити
}

function Card({ title, children }: CardProps) {
  return (
    <section className="card">
      <h2 className="card-title">{title}</h2>
      <div className="card-body">{children}</div>
    </section>
  );
}

function App() {
  return (
    <>
      <Card title="Погода">
        <p>Київ: +14°C, хмарно</p>
      </Card>

      <Card title="Профіль">
        <img src="https://i.pravatar.cc/80?img=12" alt="Аватар" />
        <p>Іван Коваль</p>
        <button>Редагувати</button>
      </Card>
    </>
  );
}
```

**`ReactNode`** — тип, що включає JSX-елементи, рядки, числа, масиви, `null`, `undefined`, `boolean`. Його імпортують з `react` через `import type`. В документації та чужому коді ви побачите також запис `React.ReactNode` — це той самий тип, просто через namespace `React` (тоді потрібен `import * as React from "react"` або подібний імпорт).

> 💡 **Аналогія.** `Card` — рамка для картини: рамка однакова (стилі, заголовок), а картину (`children`) вставляєте будь-яку.

### Композиція компонентів

**Композиція** — збирання складного UI з простих компонентів, як з цеглинок. Замість одного гігантського компонента — дерево маленьких.

```tsx
import type { ReactNode } from "react";

function Layout({ children }: { children: ReactNode }) {
  return (
    <div className="layout">
      <Header />
      <main className="content">{children}</main>
      <Footer />
    </div>
  );
}

function Header() {
  return <header className="header">ShopUA</header>;
}

function Footer() {
  return <footer className="footer">© 2026 ShopUA</footer>;
}

function App() {
  return (
    <Layout>
      <Card title="Хіти продажу">
        <p>Скоро тут будуть товари</p>
      </Card>
    </Layout>
  );
}
```

```
App
└── Layout
    ├── Header
    ├── main
    │   └── Card
    │       └── p
    └── Footer
```

Крім `children`, можна передавати JSX в іменовані props — «слоти»:

```tsx
interface PageSectionProps {
  title: string;
  actions?: ReactNode; // місце для кнопок справа від заголовка
  children: ReactNode;
}

function PageSection({ title, actions, children }: PageSectionProps) {
  return (
    <section>
      <div className="section-header">
        <h2>{title}</h2>
        {actions}
      </div>
      {children}
    </section>
  );
}

<PageSection title="Мої замовлення" actions={<button>Фільтри</button>}>
  <p>Замовлень поки немає</p>
</PageSection>
```

Відкрийте **React DevTools → Components**, виберіть компонент — праворуч видно всі його props. Це головний інструмент для перевірки, «що прийшло в компонент».

### Рендеринг списків: `map`

Дані зазвичай приходять масивом (з API або файлу). Щоб перетворити масив даних на масив JSX-елементів, використовуємо `map` з Модуля 1:

```tsx
interface Product {
  id: number;
  title: string;
  price: number;
  inStock: boolean;
}

const products: Product[] = [
  { id: 1, title: "Навушники", price: 1299, inStock: true },
  { id: 2, title: "Чохол для телефону", price: 299, inStock: false },
  { id: 3, title: "Павербанк", price: 899, inStock: true },
];

function ProductList() {
  return (
    <ul className="product-list">
      {products.map((product) => (
        <li key={product.id}>
          {product.title} — {product.price} грн
          {!product.inStock && <span className="muted"> (немає в наявності)</span>}
        </li>
      ))}
    </ul>
  );
}
```

`map` повертає масив елементів `<li>`, а React рендерить масив як елементи підряд.

> ⚠️ Зверніть увагу на дужки: `(product) => ( <li>...</li> )` — круглі дужки означають «одразу повернути». Якщо поставите фігурні `{ }`, треба писати `return`, інакше `map` поверне масив `undefined` і список буде порожнім.

### `key` — навіщо він потрібен

У консолі без `key` з'явиться попередження: *Each child in a list should have a unique "key" prop.*

**`key`** — унікальний ідентифікатор елемента серед «братів» у списку. React використовує його, щоб зрозуміти, **який елемент який**, коли список змінюється (додали, видалили, відсортували).

> 💡 **Аналогія.** Номери місць у театрі. Якщо глядачі пересядуть, за номерами квитків легко зрозуміти, хто є хто. Без номерів доведеться «пересаджувати» всіх.

Правила `key`:

| Правило | Пояснення |
|---|---|
| Унікальний серед сусідів | У двох різних списках однакові ключі — нормально |
| Стабільний | Не змінюється між рендерами: `id` з бази даних — ідеально |
| ❌ Не `Math.random()` / `crypto.randomUUID()` під час рендеру | Новий ключ щоразу → React перестворює всі елементи |
| ⚠️ Індекс масиву — лише крайній випадок | Для статичного списку, що не сортується, не фільтрується і не змінюється |
| Ставиться на **зовнішній** елемент у `map` | На `<li>` чи `<ProductCard>`, а не всередині них |
| Не доступний як prop | `props.key` всередині компонента — `undefined`; якщо `id` потрібен, передайте його окремо |

```tsx
// ✅ key на компоненті — зовнішньому елементі в map
{products.map((p) => (
  <ProductCard key={p.id} product={p} />
))}

// ❌ key всередині компонента не допоможе
function ProductCardBad({ product }: { product: Product }) {
  return <div key={product.id}>{product.title}</div>; // React не бачить цей key для списку
}
```

Чому індекс небезпечний: якщо видалити перший елемент, усі індекси зсунуться, і React «переплутає» елементи — наприклад, введений текст або відмітка чекбокса «перескочить» на сусідній рядок. Це проявиться, коли в елементів з'явиться state (урок 07).

Якщо в `map` треба повернути кілька елементів без обгортки, використовуйте `Fragment` з ключем (скорочений запис `<>` не приймає `key`):

```tsx
import { Fragment } from "react";

const faq = [
  { id: "delivery", question: "Скільки триває доставка?", answer: "1–3 дні по Україні." },
  { id: "return", question: "Чи можна повернути товар?", answer: "Так, протягом 14 днів." },
];

function Faq() {
  return (
    <dl>
      {faq.map((item) => (
        <Fragment key={item.id}>
          <dt>{item.question}</dt>
          <dd>{item.answer}</dd>
        </Fragment>
      ))}
    </dl>
  );
}
```

### `filter` + `map` і порожній список

```tsx
interface ProductListProps {
  items: Product[];
  onlyInStock?: boolean;
}

function ProductGrid({ items, onlyInStock = false }: ProductListProps) {
  const visible = onlyInStock ? items.filter((p) => p.inStock) : items;

  if (visible.length === 0) {
    return <p className="empty">Товарів не знайдено 😔</p>;
  }

  return (
    <div className="grid">
      {visible.map((p) => (
        <ProductCard key={p.id} title={p.title} price={p.price} />
      ))}
    </div>
  );
}
```

> 💡 Готуйте дані **над `return`** (фільтрація, сортування, підрахунки), а в JSX залишайте лише `map`. Так JSX легко читати.

### Розбиття на файли

Коли компонентів багато, один `App.tsx` стає некерованим. Типова структура невеликого проєкту:

```
src/
├── components/
│   ├── Card.tsx
│   ├── ProductCard.tsx
│   └── ProductGrid.tsx
├── data/
│   └── products.ts
├── types.ts
├── App.tsx
└── main.tsx
```

```ts
// src/types.ts — спільні типи
export interface Product {
  id: number;
  title: string;
  price: number;
  inStock: boolean;
}
```

```ts
// src/data/products.ts — тестові дані
import type { Product } from "../types";

export const products: Product[] = [
  { id: 1, title: "Навушники", price: 1299, inStock: true },
  { id: 2, title: "Чохол для телефону", price: 299, inStock: false },
  { id: 3, title: "Павербанк", price: 899, inStock: true },
];
```

```tsx
// src/components/ProductCard.tsx
import type { Product } from "../types";

interface ProductCardProps {
  product: Product;
}

export function ProductCard({ product }: ProductCardProps) {
  return (
    <article className="product-card">
      <h3>{product.title}</h3>
      <p>{product.price} грн</p>
      {!product.inStock && <p className="muted">Немає в наявності</p>}
    </article>
  );
}
```

```tsx
// src/App.tsx
import { ProductCard } from "./components/ProductCard";
import { products } from "./data/products";
import "./App.css";

function App() {
  return (
    <main className="grid">
      {products.map((p) => (
        <ProductCard key={p.id} product={p} />
      ))}
    </main>
  );
}

export default App;
```

Домовленості:

- **один компонент — один файл**, назва файлу = назва компонента (`ProductCard.tsx`);
- тип props лежить у тому ж файлі, що й компонент;
- спільні типи — у `types.ts`, імпорт через `import type`;
- named export (`export function ProductCard`) — зручніший для автоімпорту в VS Code і рефакторингу; default export теж допустимий — головне, однаково в проєкті.

Детальніше про архітектуру папок — в уроці 13.

## 🛠 Практика в класі

### Завдання 1. Перевикористовувана картка

У проєкті з уроку 05 створіть `src/components/UserCard.tsx`. Props: `name: string`, `role: string`, `avatarUrl: string`, `isOnline?: boolean` (за замовчуванням `false`), `skills: string[]`. Покажіть 3 картки з різними даними. Зелена крапка онлайн-статусу — лише якщо `isOnline`. Навички поки виведіть рядком через `skills.join(", ")`.

<details><summary>Рішення</summary>

```tsx
// src/components/UserCard.tsx
interface UserCardProps {
  name: string;
  role: string;
  avatarUrl: string;
  isOnline?: boolean;
  skills: string[];
}

export function UserCard({ name, role, avatarUrl, isOnline = false, skills }: UserCardProps) {
  return (
    <article className="user-card">
      <img src={avatarUrl} alt={name} width={72} height={72} />
      <h3>
        {name} {isOnline && <span className="online-dot" title="Онлайн">●</span>}
      </h3>
      <p>{role}</p>
      <p className="muted">{skills.join(", ")}</p>
    </article>
  );
}
```

```tsx
// src/App.tsx
import { UserCard } from "./components/UserCard";

function App() {
  return (
    <main className="grid">
      <UserCard name="Олена" role="Frontend Intern" avatarUrl="https://i.pravatar.cc/72?img=47" isOnline skills={["React", "TS"]} />
      <UserCard name="Іван" role="Mobile Intern" avatarUrl="https://i.pravatar.cc/72?img=12" skills={["React Native"]} />
      <UserCard name="Марта" role="QA Intern" avatarUrl="https://i.pravatar.cc/72?img=32" isOnline skills={["Testing", "Git"]} />
    </main>
  );
}

export default App;
```

</details>

### Завдання 2. Список з даних + `key`

1. Створіть `src/types.ts` з `interface Contact { id: string; name: string; phone: string; isFavorite: boolean }`.
2. Створіть `src/data/contacts.ts` з масивом з 5 контактів.
3. Компонент `ContactList` з props `contacts: Contact[]` і `title: string` рендерить список через `map` з `key={contact.id}`.
4. В `App` покажіть два списки: «Обрані» (лише `isFavorite`) і «Всі контакти».
5. Якщо список порожній — показати «Контактів немає».

<details><summary>Рішення</summary>

```ts
// src/types.ts
export interface Contact {
  id: string;
  name: string;
  phone: string;
  isFavorite: boolean;
}
```

```ts
// src/data/contacts.ts
import type { Contact } from "../types";

export const contacts: Contact[] = [
  { id: "c1", name: "Олена Петренко", phone: "+380671112233", isFavorite: true },
  { id: "c2", name: "Іван Коваль", phone: "+380502223344", isFavorite: false },
  { id: "c3", name: "Марта Шевчук", phone: "+380933334455", isFavorite: true },
  { id: "c4", name: "Андрій Мельник", phone: "+380664445566", isFavorite: false },
  { id: "c5", name: "Софія Бондар", phone: "+380735556677", isFavorite: false },
];
```

```tsx
// src/components/ContactList.tsx
import type { Contact } from "../types";

interface ContactListProps {
  title: string;
  contacts: Contact[];
}

export function ContactList({ title, contacts }: ContactListProps) {
  return (
    <section>
      <h2>{title} ({contacts.length})</h2>
      {contacts.length === 0 ? (
        <p className="muted">Контактів немає</p>
      ) : (
        <ul>
          {contacts.map((contact) => (
            <li key={contact.id}>
              {contact.isFavorite && "⭐ "}
              {contact.name} — <a href={`tel:${contact.phone}`}>{contact.phone}</a>
            </li>
          ))}
        </ul>
      )}
    </section>
  );
}
```

```tsx
// src/App.tsx
import { ContactList } from "./components/ContactList";
import { contacts } from "./data/contacts";

function App() {
  const favorites = contacts.filter((c) => c.isFavorite);
  return (
    <main>
      <ContactList title="Обрані" contacts={favorites} />
      <ContactList title="Всі контакти" contacts={contacts} />
    </main>
  );
}

export default App;
```

</details>

### Завдання 3. Композиція з `children`

Створіть компоненти `Card` (props: `title: string`, `footer?: ReactNode`, `children: ReactNode`) і `Layout` (`children`). Оберніть `ContactList` і `UserCard` з попередніх завдань у `Card` всередині `Layout`. У футері однієї з карток — кнопка «Показати всіх».

<details><summary>Рішення</summary>

```tsx
// src/components/Card.tsx
import type { ReactNode } from "react";

interface CardProps {
  title: string;
  footer?: ReactNode;
  children: ReactNode;
}

export function Card({ title, footer, children }: CardProps) {
  return (
    <section className="card">
      <h2 className="card-title">{title}</h2>
      <div className="card-body">{children}</div>
      {footer && <div className="card-footer">{footer}</div>}
    </section>
  );
}
```

```tsx
// src/components/Layout.tsx
import type { ReactNode } from "react";

export function Layout({ children }: { children: ReactNode }) {
  return (
    <div className="layout">
      <header className="header">Мій застосунок</header>
      <main>{children}</main>
    </div>
  );
}
```

```tsx
// src/App.tsx (фрагмент)
<Layout>
  <Card title="Команда">
    <UserCard name="Олена" role="Frontend Intern" avatarUrl="https://i.pravatar.cc/72?img=47" skills={["React"]} />
  </Card>
  <Card title="Контакти" footer={<button>Показати всіх</button>}>
    <ContactList title="Обрані" contacts={favorites} />
  </Card>
</Layout>
```

</details>

## ❌ Типові помилки початківців

| Помилка | Чому | Як правильно |
|---|---|---|
| `function Card(title, price)` | Props приходять **одним об'єктом** | `function Card({ title, price }: CardProps)` |
| Props без типу | `implicit any`, жодних підказок | Описати `interface CardProps` |
| `price="150"` для числа | Передається рядок | `price={150}` |
| Змінюють props усередині компонента | Props належать батьку, компонент має бути чистим | Обчислити нову змінну; для змін — state (урок 07) |
| Немає `key` у `map` або `key={index}` у динамічному списку | Попередження, баги при видаленні/сортуванні | `key={item.id}` |
| `key={Math.random()}` | Новий ключ щоразу — React перестворює елементи | Стабільний `id` з даних |
| `key` всередині дочірнього компонента | React бачить лише `key` на елементі в `map` | `<Item key={x.id} ... />` |
| `map((x) => { <li>{x}</li> })` | Фігурні дужки без `return` → `undefined` | `map((x) => (<li>...</li>))` |
| Тип `children: JSX.Element` | Не приймає рядки, масиви, `null` | `children: ReactNode` |
| `import { ReactNode } from "react"` | Помилка через `verbatimModuleSyntax` | `import type { ReactNode } from "react"` |

## 🏠 Домашнє завдання (~4 год)

Продовжуйте в репозиторії `react-portfolio-card` (урок 05) **або** створіть новий `react-shop-catalog`. Нова гілка `homework-06`, здача — Pull Request з описом і скріншотом.

### 1. Базовий — «Рефакторинг візитки» (≈1 год)

Розбийте візитку з уроку 05 на файли в `src/components/`. Дані перенесіть у `src/data/profile.ts`, типи — у `src/types.ts`. Кожен компонент отримує дані **через props** (жоден компонент, крім `App`, не імпортує дані напряму). Навички рендеряться через `map` з `key`.

### 2. Базовий — «Каталог товарів» (≈1.5 год)

Створіть `src/data/products.ts` з 8+ товарами (`id`, `title`, `price`, `oldPrice?`, `category` — literal union, `rating`, `imageUrl`, `inStock`). Компоненти:

- `ProductCard` — фото, назва, ціна; стара ціна закреслена (`<s>`) лише якщо `oldPrice` є; бейдж «Немає в наявності»;
- `ProductGrid` — props `products: Product[]`, рендерить картки; порожній стан;
- `Rating` — props `value: number`, `max?: number` (за замовчуванням 5), показує зірки ★/☆ (підказка: `"★".repeat(...)`).

### 3. Середній — «Секції за категоріями» (≈1 год)

Компонент `Section` з `title`, `children` і optional `actions: ReactNode`. На головній сторінці покажіть окрему секцію для кожної категорії (масив категорій теж перебирається через `map`), у кожній — `ProductGrid` з товарами цієї категорії. Окремо — секція «Зараз зі знижкою» (товари з `oldPrice`).

### 4. ⭐ Просунутий — «Дані з API» (≈30 хв)

Збережіть у `src/data/` JSON-відповідь `https://dummyjson.com/products?limit=12` (як `.json` файл або `.ts` константу), опишіть типи з урахуванням уроку 04 (`Pick` лише потрібних полів) і відрендеріть каталог з цих даних. У README поясніть, які поля API ви використали й чому.

### Критерії оцінювання

| Критерій | Бали |
|---|:---:|
| Здача через PR, структура `components/`, `data/`, `types.ts`, `npm run build` без помилок | 15 |
| Усі props типізовані, optional props зі значеннями за замовчуванням, без `any` | 25 |
| Списки через `map` зі стабільним `key` (не index, не random) | 20 |
| Композиція: `children: ReactNode` і слот-prop у `Section` | 20 |
| Умовний рендеринг (стара ціна, наявність, порожній стан) | 10 |
| Завдання 4 / охайність коду та стилів | 10 |
| **Разом** | **100** |

## ❓ Питання для самоперевірки

1. Що таке props і як React передає їх у компонент?
2. Як задати значення за замовчуванням для optional prop?
3. Чому компонент не повинен змінювати свої props?
4. Що таке `children` і який тип для нього використовувати?
5. Що таке композиція компонентів? Наведіть приклад.
6. Навіщо React потрібен `key` у списках?
7. Чому `key={index}` небезпечний у списку, де елементи видаляються або сортуються?
8. Де саме має стояти `key`, якщо в `map` рендериться власний компонент?
9. Як передати в компонент число, boolean `true` і об'єкт?
10. Чому типи імпортують через `import type`?

<details><summary>Відповіді (для викладача)</summary>

1. Props — вхідні дані компонента. React збирає атрибути JSX-тега в один об'єкт і передає його функції-компоненту першим аргументом.
2. У деструктуризації: `function Button({ size = "md" }: ButtonProps)`; в інтерфейсі prop позначається `?`.
3. Props належать батьківському компоненту; компоненти мають бути чистими функціями (однакові props → однаковий результат). Для змінних даних — state.
4. Вміст між відкриваючим і закриваючим тегом компонента; тип `ReactNode` з `react`.
5. Побудова UI з менших компонентів, вкладаючи їх один в одного: `Layout` → `Card` → `ProductCard`; через `children` або props-слоти.
6. Щоб ідентифікувати елементи між рендерами й правильно оновлювати, переміщувати чи видаляти саме потрібні елементи DOM (і зберігати їхній стан).
7. Після видалення/сортування індекси зсуваються, той самий key належить іншому елементу → React плутає елементи, стан «перескакує», зайві перерендери.
8. На зовнішньому елементі, який повертає `map`: `<ProductCard key={p.id} ... />`, а не всередині `ProductCard`.
9. `count={5}`, `isActive` (або `isActive={true}`), `address={{ city: "Київ" }}`.
10. У шаблоні Vite увімкнено `verbatimModuleSyntax`: імпорти лише типів мають бути позначені `type`, щоб їх гарантовано видалило з JS-коду.

</details>

## 📚 Корисні ресурси

- [react.dev — Passing Props to a Component](https://react.dev/learn/passing-props-to-a-component)
- [react.dev — Rendering Lists](https://react.dev/learn/rendering-lists)
- [react.dev — Importing and Exporting Components](https://react.dev/learn/importing-and-exporting-components)
- [react.dev — Keeping Components Pure](https://react.dev/learn/keeping-components-pure)
- [react.dev — Using TypeScript (Typing component props)](https://react.dev/learn/typescript#typing-component-props)
- [React TypeScript Cheatsheet — Basic Props Types](https://react-typescript-cheatsheet.netlify.app/docs/basic/getting-started/basic_type_example)
- [DummyJSON — Products](https://dummyjson.com/docs/products)

**Наступний урок:** [07-usestate-deep-dive.md](07-usestate-deep-dive.md) — useState Deep Dive та обробка подій
