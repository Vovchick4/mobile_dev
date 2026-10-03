# Урок 05. Вступ у React: Vite, JSX, перший компонент

> **Модуль 2. TypeScript та Основи React** · Аудиторно: 2 год · Самостійно: 4 год

## 🎯 Мета уроку

Зрозуміти, що таке React і чому його використовують, створити перший React + TypeScript проєкт на Vite та написати власні компоненти з JSX, виразами й умовним рендерингом.

**Після уроку студент зможе:**

- пояснити, що таке React, SPA та ідею virtual DOM;
- пояснити роль npm, `package.json` і ES modules (`import`/`export`);
- створити проєкт командою `npm create vite@latest` з шаблоном `react-ts` і орієнтуватися в його структурі;
- писати JSX за його правилами (один корінь, `className`, закриті теги, `{}` для виразів);
- створювати function components і рендерити в них змінні та вирази;
- показувати різний UI залежно від умови (`if`, `? :`, `&&`).

## 📋 Передумови

- Уроки 01–04 цього модуля (TypeScript: типи, interfaces, functions, generics).
- HTML/CSS на базовому рівні, DOM і події (Модуль 1), Git/GitHub.
- Встановлені Node.js LTS, VS Code, браузер Chrome; бажано — розширення **React Developer Tools**.

## ⏱ План заняття (для викладача)

| Час | Етап | Що робимо |
|---|---|---|
| 0:00–0:15 | Теорія | Що таке React, проблема ручного DOM, SPA, virtual DOM |
| 0:15–0:30 | Теорія | npm, `package.json`, ES modules: `import`/`export` |
| 0:30–0:50 | Live coding | `npm create vite@latest`, структура проєкту, `npm run dev`, HMR |
| 0:50–1:15 | Теорія + live coding | JSX: правила, вирази в `{}`, атрибути, стилі; перший компонент |
| 1:15–1:25 | Live coding | Умовний рендеринг: `if`, тернарний оператор, `&&` |
| 1:25–1:55 | Практика в класі | Завдання 1–3 |
| 1:55–2:00 | Підсумок | Питання, ДЗ |

## 📖 Теорія

### Проблема: оновлення DOM вручну

У Модулі 1 ми змінювали сторінку через DOM API:

```js
// Vanilla JS: лічильник кошика
let cartCount = 0;
const badge = document.querySelector("#cart-badge");
const button = document.querySelector("#add-btn");

button.addEventListener("click", () => {
  cartCount++;
  badge.textContent = cartCount;           // не забути оновити число
  badge.hidden = cartCount === 0;          // і видимість
  document.title = `Кошик (${cartCount})`; // і заголовок...
});
```

Коли на сторінці десятки таких місць, легко забути оновити якесь із них — і інтерфейс «розходиться» з даними.

### Що таке React

**React** — JavaScript-бібліотека для створення інтерфейсів з **компонентів**. Головна ідея — **декларативність**:

| Імперативно (vanilla JS) | Декларативно (React) |
|---|---|
| «Знайди елемент, зміни текст, сховай кнопку...» | «Ось як має виглядати UI для таких даних» |
| Ви керуєте кожною зміною DOM | React сам оновлює DOM, коли змінюються дані |

> 💡 **Аналогія.** Імперативно — ви кажете таксисту кожен поворот. Декларативно — називаєте адресу, а маршрут він будує сам.

**Компонент** — це функція, яка повертає опис шматка інтерфейсу. Сторінка складається з компонентів, як конструктор LEGO: `Header`, `ProductCard`, `CartButton`, `Footer`.

React — найпопулярніша бібліотека для фронтенду, а **React Native** використовує ті самі компоненти та hooks для мобільних застосунків. Те, що ви вивчите в цьому модулі, напряму знадобиться в мобільній розробці.

### SPA — Single Page Application

| Класичний сайт (MPA) | SPA |
|---|---|
| Кожен клік на посилання — новий HTML з сервера | Один HTML, далі JavaScript змінює вміст сторінки |
| Сторінка «блимає» при переході | Переходи миттєві, як у застосунку |
| Сервер генерує HTML | Сервер віддає дані (JSON через API), UI будує браузер |

Застосунок, який ми створимо, — SPA: `index.html` майже порожній, а весь інтерфейс малює React.

### Ідея virtual DOM

Змінювати реальний DOM — відносно повільно. React робить так:

1. Компонент повертає **опис** UI — легкі JS-об'єкти (їх часто називають **virtual DOM**).
2. Коли дані змінюються, React викликає компонент знову й отримує новий опис.
3. React **порівнює** новий опис зі старим (цей процес називається *reconciliation*).
4. У реальному DOM змінюються **лише ті місця, що відрізняються**.

```
дані змінились → новий опис UI → порівняння зі старим → мінімальні зміни в DOM
```

> 💡 **Аналогія.** Архітектор не зносить будинок, щоб переставити вікно: він порівнює старе і нове креслення та змінює лише вікно.

Вам не треба керувати цим процесом — достатньо описати, як UI виглядає для поточних даних.

### npm і `package.json`

**npm** (Node Package Manager) — менеджер пакетів: завантажує бібліотеки (React, Vite, TypeScript) з реєстру [npmjs.com](https://www.npmjs.com/).

| Файл / папка | Що це |
|---|---|
| `package.json` | «Паспорт» проєкту: назва, скрипти, список залежностей |
| `dependencies` | Пакети, потрібні застосунку під час роботи (`react`, `react-dom`) |
| `devDependencies` | Пакети лише для розробки (`typescript`, `vite`, `@types/react`) |
| `package-lock.json` | Точні версії всіх пакетів — **комітити обов'язково** |
| `node_modules/` | Завантажені пакети — **не комітити** (є в `.gitignore`) |

```bash
npm install            # встановити все з package.json (після git clone)
npm install dayjs      # додати пакет у dependencies
npm install -D vitest  # додати пакет у devDependencies
npm run dev            # запустити скрипт "dev" з package.json
```

### ES modules: `import` і `export`

Код React-застосунку розбитий на файли-**модулі**. Кожен файл має власну область видимості й явно каже, що віддає назовні.

```ts
// src/utils/format.ts
export function formatPrice(amount: number): string {   // named export
  return `${amount.toFixed(2)} грн`;
}

export const CURRENCY = "UAH";                            // named export

export default function greet(name: string): string {    // default export (один на файл)
  return `Привіт, ${name}!`;
}
```

```ts
// src/main.ts
import greet, { formatPrice, CURRENCY } from "./utils/format"; // default + named
import { useState } from "react";                            // з npm-пакета — без ./

console.log(greet("Олена"));       // Привіт, Олена!
console.log(formatPrice(99.5));    // 99.50 грн
```

| | Named export | Default export |
|---|---|---|
| Скільки у файлі | Скільки завгодно | Один |
| Імпорт | `import { formatPrice } from ...` — ім'я має збігатися | `import anyName from ...` — ім'я довільне |
| Використання в React | Утиліти, кілька компонентів з файлу | Часто — головний компонент файлу |

Для імпорту **лише типів** використовуйте `import type`:

```ts
import type { User } from "./types";
```

> ⚠️ У шаблоні Vite увімкнена опція `verbatimModuleSyntax`, тому типи **треба** імпортувати через `import type` (або `import { type User }`), інакше буде помилка компіляції.

### Створюємо проєкт на Vite

**Vite** — інструмент збирання (build tool): запускає dev-сервер з миттєвим оновленням і збирає оптимізований продакшн-білд. Він сам компілює TypeScript і JSX.

```bash
npm create vite@latest my-first-react -- --template react-ts
cd my-first-react
npm install
npm run dev
```

> 💡 Залежно від версії Vite, майстер може поставити додаткові питання (наприклад, «Install with npm and start now?»). Якщо погодитися, `npm install` і `npm run dev` виконаються автоматично.

У терміналі з'явиться адреса на зразок `http://localhost:5173/` — відкрийте її. Змініть текст у `src/App.tsx`, збережіть — сторінка оновиться миттєво без перезавантаження. Це **HMR** (Hot Module Replacement).

Зупинити сервер — `Ctrl + C` у терміналі.

### Структура проєкту

```
my-first-react/
├── node_modules/          # залежності (не комітимо)
├── public/                # статичні файли «як є» (favicon, іконки)
├── src/                   # ВЕСЬ наш код тут
│   ├── assets/            # картинки, які імпортуємо в код
│   ├── App.css            # стилі компонента App
│   ├── App.tsx            # головний компонент застосунку
│   ├── index.css          # глобальні стилі
│   └── main.tsx           # точка входу: монтує React у сторінку
├── index.html             # єдина HTML-сторінка SPA
├── package.json
├── tsconfig.json          # посилається на tsconfig.app.json і tsconfig.node.json
├── tsconfig.app.json      # налаштування TS для коду в src/ (strict за замовчуванням)
├── tsconfig.node.json     # налаштування TS для vite.config.ts
├── vite.config.ts         # налаштування Vite (плагін React)
└── .gitignore
```

У проєкті також буде конфіг лінтера (ESLint або oxlint — залежить від версії шаблону); детально про лінтери — в уроці 13.

Ланцюжок запуску:

```html
<!-- index.html -->
<body>
  <div id="root"></div>                                  <!-- сюди React все намалює -->
  <script type="module" src="/src/main.tsx"></script>
</body>
```

```tsx
// src/main.tsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import "./index.css";
import App from "./App.tsx";

createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <App />
  </StrictMode>,
);
```

- `createRoot(...)` — створює React-«корінь» у `<div id="root">`.
- `!` наприкінці `getElementById("root")!` — **non-null assertion**: «я впевнений, що елемент існує, це не `null`». Використовуйте його лише там, де це гарантовано.
- `<StrictMode>` — режим розробки, що допомагає знаходити помилки (у dev-режимі деякі функції викликаються двічі — це нормально).

> 💡 Файли з JSX мають розширення **`.tsx`**, звичайні TS-файли — `.ts`.

### Перший компонент

Очистіть `src/App.tsx` і напишіть:

```tsx
// src/App.tsx
function App() {
  return (
    <main>
      <h1>Мій перший React-застосунок</h1>
      <p>Вчу React + TypeScript 🚀</p>
    </main>
  );
}

export default App;
```

Правила компонента:

1. Компонент — **звичайна функція**, яка повертає JSX.
2. Назва — **з великої літери** (`App`, `ProductCard`). З малої React вважатиме тег HTML-елементом.
3. Використовується як тег: `<App />`.

Створимо ще один компонент і вкладемо його:

```tsx
function Header() {
  return (
    <header>
      <h1>ShopUA</h1>
    </header>
  );
}

function App() {
  return (
    <main>
      <Header />
      <Header />  {/* компонент можна використати скільки завгодно разів */}
    </main>
  );
}

export default App;
```

> 💡 Імпортувати `React` для JSX у React 19 не потрібно — Vite налаштований на новий JSX transform (`"jsx": "react-jsx"` у `tsconfig.app.json`).

### Що таке JSX

**JSX** — синтаксис, схожий на HTML, всередині JavaScript/TypeScript. Це **не** HTML і не рядок: під час збирання він перетворюється на виклики функцій.

```tsx
const title = <h1 className="title">Привіт</h1>;
// після компіляції приблизно:
// const title = jsx("h1", { className: "title", children: "Привіт" });
```

Тому JSX — це **вираз**: його можна зберегти в змінну, повернути з функції, поставити в тернарний оператор.

### Правила JSX

#### 1. Один кореневий елемент

```tsx
// ❌ Помилка: JSX expressions must have one parent element.
function Bad() {
  return (
    <h1>Заголовок</h1>
    <p>Текст</p>
  );
}

// ✅ Обгортка-елемент
function Good1() {
  return (
    <div>
      <h1>Заголовок</h1>
      <p>Текст</p>
    </div>
  );
}

// ✅ Fragment <>...</> — групує без зайвого div у DOM
function Good2() {
  return (
    <>
      <h1>Заголовок</h1>
      <p>Текст</p>
    </>
  );
}
```

#### 2. Усі теги закриті

```tsx
<img src="/logo.svg" alt="Логотип" />   // ✅ а не <img ...>
<br />
<input type="text" />
```

#### 3. Атрибути — camelCase, деякі перейменовані

| HTML | JSX | Чому |
|---|---|---|
| `class` | `className` | `class` — зарезервоване слово JS |
| `for` | `htmlFor` | `for` — зарезервоване слово JS |
| `tabindex` | `tabIndex` | camelCase |
| `onclick` | `onClick` | події — camelCase (урок 07) |
| `aria-label`, `data-id` | без змін | виняток: `aria-*` і `data-*` пишуться через дефіс |

```tsx
<label htmlFor="email" className="form-label">Email</label>
<input id="email" type="email" aria-label="Ваш email" />
```

#### 4. `style` — об'єкт, а не рядок

```tsx
// Подвійні дужки: зовнішні {} — «тут JS-вираз», внутрішні {} — об'єкт
<p style={{ color: "crimson", fontSize: 18, marginTop: "8px" }}>Знижка -20%</p>
// fontSize: 18 → React додасть "px" автоматично
```

> 💡 Для більшості стилів використовуйте CSS-класи (`className`), а `style` — для динамічних значень.

#### 5. Коментарі в JSX

```tsx
<div>
  {/* Це коментар у JSX */}
  <p>Текст</p>
</div>
```

### Вирази в фігурних дужках `{}`

У `{}` можна вставити **будь-який JS-вираз** (те, що повертає значення):

```tsx
const user = { firstName: "Олена", lastName: "Петренко", avatar: "https://i.pravatar.cc/100?img=5" };
const itemsInCart = 3;
const price = 1299;

function formatPrice(value: number): string {
  return `${value.toLocaleString("uk-UA")} грн`;
}

function UserGreeting() {
  return (
    <div>
      <img src={user.avatar} alt={`Аватар ${user.firstName}`} width={64} />
      <h2>Привіт, {user.firstName} {user.lastName}!</h2>
      <p>Товарів у кошику: {itemsInCart}</p>
      <p>Разом: {formatPrice(price * itemsInCart)}</p>
      <p>Сьогодні: {new Date().toLocaleDateString("uk-UA")}</p>
      <p>{itemsInCart > 5 ? "Ви справжній шопоголік!" : "Додайте ще щось 🙂"}</p>
    </div>
  );
}
```

Що можна і не можна рендерити:

| Значення | Що побачимо |
|---|---|
| `"текст"`, `42` | текст / число |
| JSX-елемент | елемент |
| `true`, `false`, `null`, `undefined` | **нічого** (зручно для умов) |
| масив JSX-елементів | елементи підряд (детально — урок 06) |
| об'єкт `{ name: "Олена" }` | ❌ помилка: *Objects are not valid as a React child* |

> ⚠️ У `{}` — лише **вирази**. `if`, `for`, `const x = ...` всередині JSX писати не можна. Логіку виносьте над `return`.

### Умовний рендеринг

Покажемо різний UI залежно від даних. Поки дані — це звичайні константи; в уроці 06 вони прийдуть через props, а в уроці 07 — зі стану.

#### `if` з раннім `return`

```tsx
const isLoggedIn = false;

function AccountPanel() {
  if (!isLoggedIn) {
    return <button>Увійти</button>;
  }
  return <p>Ласкаво просимо назад!</p>;
}
```

#### Тернарний оператор `? :` — «або це, або те»

```tsx
const isOnline = true;

function UserStatus() {
  return (
    <p className={isOnline ? "status online" : "status offline"}>
      {isOnline ? "🟢 Онлайн" : "⚪ Був(ла) нещодавно"}
    </p>
  );
}
```

#### `&&` — «показати або нічого»

```tsx
const unreadMessages = 4;
const isAdmin = false;

function Toolbar() {
  return (
    <nav>
      <a href="/">Головна</a>
      {isAdmin && <a href="/admin">Адмінка</a>}
      {unreadMessages > 0 && <span className="badge">{unreadMessages}</span>}
    </nav>
  );
}
```

> ⚠️ **Пастка з нулем.** `{count && <Badge />}` при `count === 0` виведе на сторінку **«0»**, бо `0` — falsy-значення, яке React рендерить як число. Завжди пишіть порівняння: `{count > 0 && <Badge />}`.

#### Змінна з JSX

```tsx
type Weather = "sunny" | "rainy" | "snowy";
const forecast: { city: string; weather: Weather } = { city: "Львів", weather: "rainy" };

function WeatherIcon() {
  let icon;
  if (forecast.weather === "sunny") icon = <span>☀️</span>;
  else if (forecast.weather === "rainy") icon = <span>🌧️</span>;
  else icon = <span>❄️</span>;

  return <div className="weather">{icon} Погода у місті {forecast.city}</div>;
}
```

| Спосіб | Коли використовувати |
|---|---|
| `if` + `return` | Компонент повністю різний у різних випадках |
| `? :` | Два варіанти в одному місці |
| `&&` | Показати або нічого (з boolean-умовою!) |
| змінна + `if` | Складна логіка з кількома варіантами |
| `return null` | Компонент нічого не повинен показувати |

### React Developer Tools

Встановіть розширення [React Developer Tools](https://react.dev/learn/react-developer-tools) для Chrome. У DevTools з'являться вкладки **Components** (дерево компонентів) і **Profiler**. Ми активно використовуватимемо їх з уроку 06.

## 🛠 Практика в класі

### Завдання 1. Створення проєкту і перший commit

1. Створіть проєкт `npm create vite@latest react-intro -- --template react-ts`.
2. Запустіть `npm run dev`, відкрийте сторінку.
3. Повністю очистіть `App.tsx` (залиште компонент з `<h1>Hello, React!</h1>`), видаліть вміст `App.css`.
4. Ініціалізуйте Git, зробіть перший commit, створіть репозиторій на GitHub і зробіть push.

**Очікуваний результат:** сторінка з заголовком «Hello, React!», репозиторій на GitHub без `node_modules`.

<details><summary>Рішення</summary>

```bash
npm create vite@latest react-intro -- --template react-ts
cd react-intro
npm install
npm run dev
# в іншому терміналі:
git init
git add .
git commit -m "chore: init Vite React TS project"
git branch -M main
git remote add origin https://github.com/<username>/react-intro.git
git push -u origin main
```

```tsx
// src/App.tsx
function App() {
  return <h1>Hello, React!</h1>;
}

export default App;
```

`.gitignore` у шаблоні вже містить `node_modules` і `dist`.

</details>

### Завдання 2. Картка профілю

Створіть у `App.tsx` компонент `ProfileCard`, що показує дані з константи `profile`: аватар, ім'я, посаду, місто, кількість проєктів і «досвід у роках», обчислений з року початку навчання. Використайте `className`, `style` для одного динамічного значення і Fragment.

```tsx
const profile = {
  name: "Олена Петренко",
  role: "Frontend Intern",
  city: "Київ",
  avatarUrl: "https://i.pravatar.cc/120?img=47",
  projects: 2,
  startYear: 2025,
};
```

<details><summary>Рішення</summary>

```tsx
const profile = {
  name: "Олена Петренко",
  role: "Frontend Intern",
  city: "Київ",
  avatarUrl: "https://i.pravatar.cc/120?img=47",
  projects: 2,
  startYear: 2025,
};

function ProfileCard() {
  const years = new Date().getFullYear() - profile.startYear;
  const accentColor = profile.projects >= 2 ? "seagreen" : "gray";

  return (
    <>
      <img className="avatar" src={profile.avatarUrl} alt={`Фото: ${profile.name}`} width={120} />
      <h2>{profile.name}</h2>
      <p className="role">{profile.role} · {profile.city}</p>
      <p style={{ color: accentColor, fontWeight: 600 }}>Проєктів: {profile.projects}</p>
      <p>Навчаюся програмуванню: {years} р.</p>
    </>
  );
}

function App() {
  return (
    <main className="container">
      <ProfileCard />
    </main>
  );
}

export default App;
```

</details>

### Завдання 3. Умовний рендеринг: статус замовлення

Створіть компонент `OrderStatus`, який на основі константи `order` показує:

- `"pending"` → «⏳ Очікує оплати» і кнопку «Оплатити»;
- `"shipped"` → «🚚 В дорозі» і номер ТТН (якщо він є);
- `"delivered"` → «✅ Доставлено»;
- блок «🎁 Безкоштовна доставка», лише якщо `order.total >= 1000`;
- кількість бонусів, лише якщо вона більша за 0 (перевірте, що при `bonuses: 0` на сторінці немає «0»).

```tsx
type Status = "pending" | "shipped" | "delivered";

const order: { id: number; status: Status; total: number; bonuses: number; trackingNumber?: string } = {
  id: 1024,
  status: "shipped",
  total: 1450,
  bonuses: 0,
  trackingNumber: "20450012345678",
};
```

Змінюйте значення в константі й перевіряйте результат у браузері.

<details><summary>Рішення</summary>

```tsx
function OrderStatus() {
  let statusBlock;
  if (order.status === "pending") {
    statusBlock = (
      <>
        <p>⏳ Очікує оплати</p>
        <button>Оплатити</button>
      </>
    );
  } else if (order.status === "shipped") {
    statusBlock = (
      <p>
        🚚 В дорозі
        {order.trackingNumber && <> · ТТН: {order.trackingNumber}</>}
      </p>
    );
  } else {
    statusBlock = <p>✅ Доставлено</p>;
  }

  return (
    <section>
      <h2>Замовлення №{order.id}</h2>
      {statusBlock}
      {order.total >= 1000 && <p>🎁 Безкоштовна доставка</p>}
      {order.bonuses > 0 && <p>Бонусів нараховано: {order.bonuses}</p>}
    </section>
  );
}
```

`order.trackingNumber && ...` безпечне, бо це рядок: порожній рядок React не відобразить. Для чисел завжди порівнюйте явно.

</details>

## ❌ Типові помилки початківців

| Помилка | Чому | Як правильно |
|---|---|---|
| Назва компонента з малої літери: `function card()` | React вважає `<card />` HTML-тегом | `function Card()` |
| Кілька елементів у `return` без обгортки | JSX має повертати один корінь | `<div>` або `<>...</>` |
| `class="..."`, `for="..."` | Зарезервовані слова JS | `className`, `htmlFor` |
| Незакриті теги `<img>`, `<br>` | JSX — суворий синтаксис | `<img />`, `<br />` |
| `style="color: red"` | `style` приймає об'єкт | `style={{ color: "red" }}` |
| `{count && <Badge />}` з числом | При `0` на сторінці з'являється «0» | `{count > 0 && <Badge />}` |
| `if` всередині `{}` у JSX | `{}` приймає лише вирази | Тернарний оператор або логіка над `return` |
| Рендер об'єкта `{user}` | Objects are not valid as a React child | `{user.name}` |
| Комітять `node_modules` | Сотні МБ, різні ОС | Перевірити `.gitignore` перед першим commit |
| Імпорт типу без `import type` | Помилка через `verbatimModuleSyntax` | `import type { User } from "./types"` |

## 🏠 Домашнє завдання (~4 год)

Створіть **новий** репозиторій `react-portfolio-card` (Vite + React + TS). Роботу ведіть у гілці `homework-05`, здача — Pull Request у `main` з описом і скріншотом результату.

### 1. Базовий — «Сторінка-візитка» (≈1.5 год)

Компонент `App`, що складається з **мінімум 4 компонентів** в одному файлі `App.tsx`: `Header` (ім'я, посада), `About` (2–3 речення про себе), `Skills` (кілька навичок — поки що просто розмітка), `Contacts` (email, GitHub, посилання з `target="_blank"` і `rel="noreferrer"`). Дані — у константах над компонентами. Додайте стилі в `App.css` через `className`.

### 2. Базовий — «Вирази в JSX» (≈30 хв)

Додайте в `About` обчислювані значення: вік або кількість місяців навчання (з дати), поточну дату в українському форматі, ваше ім'я великими літерами через метод рядка.

### 3. Середній — «Умовний рендеринг» (≈1 год)

Опишіть `type Profile` і створіть константу `const profile: Profile = {...}` з полями `isOpenToWork: boolean`, `level: "intern" | "junior" | "middle"` і `completedProjects: number`. Покажіть:

- бейдж «Відкритий(а) до пропозицій» лише якщо `isOpenToWork`;
- різний текст і колір бейджа для кожного `level` (через змінну + `if` або тернарні оператори);
- блок «Проєкти: N» лише якщо `completedProjects > 0`, інакше — «Перший проєкт уже скоро!».

Перевірте всі комбінації значень і в описі PR вкажіть, що перевірили.

> 💡 Чому поля в об'єкті з типом, а не окремі `const level: Level = "intern"`? TS звужує тип окремої константи до конкретного значення (`"intern"`), і порівняння `level === "junior"` стане помилкою «This comparison appears to be unintentional». Поле об'єкта зберігає оголошений union-тип. В уроках 06–07 такі дані прийдуть через props і state, і проблема зникне.

### 4. ⭐ Просунутий — «Деплой» (≈1 год)

Задеплойте застосунок на [Vercel](https://vercel.com/) або [Netlify](https://www.netlify.com/) (імпорт репозиторію з GitHub, build command `npm run build`, output `dist`). Додайте посилання на живу версію в `README.md` і в опис PR. Переконайтеся, що `npm run build` проходить локально без помилок TypeScript.

### Критерії оцінювання

| Критерій | Бали |
|---|:---:|
| Проєкт створено на Vite `react-ts`, `node_modules` не в репозиторії, здача через PR | 15 |
| Завдання 1: 4+ компоненти з PascalCase-назвами, коректний JSX, стилі через `className` | 30 |
| Завдання 2: вирази в `{}`, логіка винесена над `return` | 15 |
| Завдання 3: усі три види умовного рендерингу, немає «0»-пастки | 25 |
| Завдання 4: робоче посилання на деплой у README | 10 |
| `npm run build` без помилок, охайний код і commit-повідомлення | 5 |
| **Разом** | **100** |

## ❓ Питання для самоперевірки

1. Чим декларативний підхід React відрізняється від імперативної роботи з DOM?
2. Що таке SPA і чим вона відрізняється від класичного багатосторінкового сайту?
3. Поясніть своїми словами ідею virtual DOM.
4. Чим `dependencies` відрізняються від `devDependencies`? Чому `node_modules` не комітять, а `package-lock.json` — комітять?
5. Яка різниця між named і default export?
6. Яку роль виконують файли `index.html` і `src/main.tsx`?
7. Чому назва компонента має бути з великої літери?
8. Назвіть 4 правила JSX, які відрізняють його від HTML.
9. Що виведе `{0 && <p>Текст</p>}` і як цього уникнути?
10. Які значення React не рендерить взагалі?

<details><summary>Відповіді (для викладача)</summary>

1. Імперативно ми покроково змінюємо DOM; декларативно — описуємо, як має виглядати UI для поточних даних, а React сам оновлює DOM.
2. SPA завантажує одну HTML-сторінку, а далі JavaScript змінює вміст без повного перезавантаження; MPA отримує новий HTML з сервера на кожен перехід.
3. Компонент повертає легкий опис UI (об'єкти); при змінах React порівнює новий опис зі старим і застосовує до реального DOM лише різницю.
4. `dependencies` потрібні застосунку під час роботи, `devDependencies` — лише для розробки/збирання. `node_modules` відновлюється командою `npm install` і дуже великий; `package-lock.json` фіксує точні версії для всіх у команді.
5. Named export — багато на файл, імпорт за точним ім'ям у `{}`; default — один на файл, імпорт під будь-яким ім'ям.
6. `index.html` містить `<div id="root">` і підключає `main.tsx`; `main.tsx` створює React-корінь (`createRoot`) і рендерить `<App />`.
7. JSX-теги з малої літери React трактує як HTML-елементи, з великої — як компоненти.
8. Один кореневий елемент; усі теги закриті; `className`/`htmlFor` і camelCase-атрибути; `style` як об'єкт; вирази в `{}`; коментарі `{/* */}`.
9. Виведе «0». Використовувати явне порівняння: `{count > 0 && ...}` або тернарний оператор.
10. `true`, `false`, `null`, `undefined` (порожній рядок теж нічого не покаже).

</details>

## 📚 Корисні ресурси

- [react.dev — Quick Start](https://react.dev/learn)
- [react.dev — Your First Component](https://react.dev/learn/your-first-component)
- [react.dev — Writing Markup with JSX](https://react.dev/learn/writing-markup-with-jsx)
- [react.dev — JavaScript in JSX with Curly Braces](https://react.dev/learn/javascript-in-jsx-with-curly-braces)
- [react.dev — Conditional Rendering](https://react.dev/learn/conditional-rendering)
- [react.dev — Using TypeScript](https://react.dev/learn/typescript)
- [Vite — Getting Started](https://vite.dev/guide/)
- [javascript.info (uk) — Модулі, вступ](https://uk.javascript.info/modules-intro)
- [npm Docs — About npm](https://docs.npmjs.com/about-npm)

**Наступний урок:** [06-components-props.md](06-components-props.md) — Компоненти та props, списки, key
