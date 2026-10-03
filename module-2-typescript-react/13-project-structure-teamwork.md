# Урок 13. Структура проєкту, ESLint/Prettier, дебаг, code review

> **Модуль 2. TypeScript та Основи React** · Аудиторно: 2 год · Самостійно: 4 год

## 🎯 Мета уроку

Перетворити «навчальний» React-проєкт на такий, який не соромно показати на співбесіді й у якому зручно працювати команді: зрозуміла структура папок, автоматичні перевірки коду, змінні оточення, інструменти дебагу та чек-лист для code review. Підготуватися до стажування: README-портфоліо й типові питання на співбесіді.

**Після уроку студент зможе:**

- організувати проєкт за feature-based структурою і налаштувати абсолютні імпорти `@/...`;
- налаштувати ESLint + Prettier і автоматичне форматування у VS Code;
- використовувати змінні оточення у Vite (`import.meta.env.VITE_*`) з типізацією;
- знаходити баги за допомогою React DevTools, breakpoints і вкладки Network;
- стилізувати компоненти через CSS Modules;
- проводити code review React-PR за чек-листом і оформлювати README для портфоліо.

## 📋 Передумови

- Модуль 1, уроки 09–12: Git, GitHub, гілки, Pull Requests.
- Уроки 05–12 цього модуля: Vite, компоненти, хуки, Context.
- Встановлене розширення [React Developer Tools](https://react.dev/learn/react-developer-tools) для Chrome/Firefox.
- Розширення VS Code: ESLint, Prettier.

## ⏱ План заняття (для викладача)

| Час | Етап | Що робимо |
|---|---|---|
| 0:00–0:10 | Розминка | Відкриваємо «хаотичний» проєкт (усі файли в `src/`) — «де тут шукати кошик?» |
| 0:10–0:30 | Теорія 1 | Feature-based структура, абсолютні імпорти, ESLint + Prettier, env-змінні |
| 0:30–0:50 | Практика 1 | Налаштовуємо Prettier, alias `@`, `.env`; виправляємо помилки лінтера |
| 0:50–1:00 | Перерва | — |
| 1:00–1:20 | Теорія 2 | React DevTools і дебаг, CSS Modules, code review чек-лист |
| 1:20–1:45 | Практика 2 | Шукаємо 4 баги в компоненті; review «чужого» PR за чек-листом |
| 1:45–2:00 | Кар'єра | README-портфоліо, типові питання на співбесіді, пояснення ДЗ |

## 📖 Теорія

### 1. Структура папок: feature-based

Поки в проєкті 5 файлів, структура не важлива. Коли їх 50+, «все в одній папці» перетворюється на смітник.

**Підхід «за типом файлу»** (`components/`, `hooks/`, `utils/`) зручний для маленьких проєктів, але код однієї фічі розкиданий по всьому дереву.

**Підхід «за фічами» (feature-based)** — групуємо все, що стосується однієї частини застосунку, в одну папку.

**Аналогія:** супермаркет. Товари розкладені не «всі коробки разом, всі пляшки разом», а за відділами: «молочка», «овочі», «побутова хімія». Шукаєте молоко — йдете у відділ, а не перебираєте всі пляшки.

```
src/
├── app/                    # «збирання» застосунку
│   ├── App.tsx
│   └── providers.tsx       # усі Context-провайдери в одному місці
├── features/               # бізнес-фічі
│   ├── movies/
│   │   ├── components/
│   │   │   ├── MovieCard.tsx
│   │   │   ├── MovieCard.module.css
│   │   │   └── MovieList.tsx
│   │   ├── hooks/
│   │   │   └── useMovies.ts
│   │   ├── api.ts          # запити саме цієї фічі
│   │   ├── types.ts        # типи Movie, Genre...
│   │   └── index.ts        # «публічний вхід» фічі
│   └── favorites/
│       ├── FavoritesContext.tsx
│       └── FavoritesPage.tsx
├── shared/                 # те, що використовують різні фічі
│   ├── ui/                 # Button, TextField, Card, List<T> (урок 12)
│   ├── hooks/              # useDebounce, useLocalStorage, useFetch (урок 11)
│   └── lib/                # formatPrice, formatDate...
├── assets/
├── main.tsx
└── index.css
```

Правила, яких варто дотримуватися:

1. **Один компонент — один файл**, назва файлу = назва компонента (`MovieCard.tsx`).
2. Компоненти — `PascalCase.tsx`, хуки — `useCamelCase.ts`, утиліти — `camelCase.ts`.
3. Фіча імпортує з `shared/`, але `shared/` **ніколи** не імпортує з `features/`.
4. Файл `index.ts` у фічі реекспортує те, що потрібно назовні:

```ts
// src/features/movies/index.ts
export { MovieList } from './components/MovieList';
export type { Movie } from './types';
```

> 💡 Не існує «єдино правильної» структури. Головне — щоб команда домовилась і дотримувалась домовленості. Для навчального проєкту з 10–30 компонентами схема вище — оптимальна.

### 2. Абсолютні імпорти `@/`

Без налаштування в глибоко вкладених файлах з'являються імпорти-«сходи»:

```ts
import { Button } from '../../../shared/ui/Button'; // 😵 скільки тут ../ ?
import { Button } from '@/shared/ui/Button';        // ✅ завжди від src/
```

Потрібно налаштувати **дві** речі: TypeScript (щоб розумів типи) і Vite (щоб збирав).

```jsonc
// tsconfig.app.json → додаємо в "compilerOptions"
{
  "compilerOptions": {
    // ...інші налаштування шаблону
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

```ts
// vite.config.ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import { fileURLToPath, URL } from 'node:url';

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: {
      '@': fileURLToPath(new URL('./src', import.meta.url)),
    },
  },
});
```

```bash
npm install -D @types/node   # щоб TypeScript знав модуль 'node:url' (у нових шаблонах уже встановлено)
```

> ⚠️ Після зміни `tsconfig` перезапустіть TS-сервер у VS Code: `Ctrl+Shift+P` → «TypeScript: Restart TS Server».

### 3. ESLint і Prettier

| Інструмент | Що робить | Приклад |
|---|---|---|
| **ESLint** (linter) | Шукає **помилки та погані практики** в коді | Хук в `if`, пропущена залежність в `useEffect`, невикористана змінна |
| **Prettier** (formatter) | **Форматує** код однаково для всіх | Лапки, крапки з комою, відступи, перенесення рядків |

**Аналогія:** ESLint — редактор, що перевіряє зміст і логіку тексту. Prettier — верстальник, що вирівнює абзаци й шрифти. Обидва потрібні, і вони не повинні сперечатися.

> ⚠️ **ESLint чи Oxlint?** Нові версії шаблону Vite `react-ts` (2026) замість ESLint містять **Oxlint** — швидкий лінтер на Rust з тими самими правилами (`rules-of-hooks`, `exhaustive-deps`, `no-unused-vars`, `no-debugger`...). Як зрозуміти, що у вас: є `eslint.config.js` → ESLint; є `.oxlintrc.json` і в `package.json` скрипт `"lint": "oxlint"` → Oxlint. Обидва варіанти — нормальні; у команді обирають один.
>
> **Якщо у вас Oxlint**, нічого додатково ставити не треба — конфіг уже готовий:
>
> ```json
> // .oxlintrc.json (з шаблону)
> {
>   "$schema": "./node_modules/oxlint/configuration_schema.json",
>   "plugins": ["react", "typescript", "oxc"],
>   "rules": {
>     "react/rules-of-hooks": "error",
>     "react/only-export-components": ["warn", { "allowConstantExport": true }]
>   }
> }
> ```
>
> Oxlint не має правил форматування, тому з Prettier не конфліктує — `eslint-config-prettier` **не потрібен** (ставте лише `prettier`), а скрипт `lint` залишається `"oxlint"`. Розширення VS Code — **Oxc** (`oxc.oxc-vscode`), автовиправлення при збереженні — `"source.fixAll.oxc": "explicit"`. Решта цього розділу (Prettier, `.prettierrc`, `format`, `formatOnSave`) — без змін.

Старші версії шаблону Vite `react-ts` містять ESLint з плагінами `typescript-eslint`, `react-hooks` і `react-refresh`. Файл `eslint.config.js` (flat config) виглядає приблизно так (деталі залежать від версії шаблону):

```js
// eslint.config.js
import js from '@eslint/js';
import globals from 'globals';
import reactHooks from 'eslint-plugin-react-hooks';
import reactRefresh from 'eslint-plugin-react-refresh';
import tseslint from 'typescript-eslint';
import { defineConfig, globalIgnores } from 'eslint/config';
import eslintConfigPrettier from 'eslint-config-prettier/flat'; // ← додаємо

export default defineConfig([
  globalIgnores(['dist']),
  {
    files: ['**/*.{ts,tsx}'],
    extends: [
      js.configs.recommended,
      tseslint.configs.recommended,
      reactHooks.configs['recommended-latest'],
      reactRefresh.configs.vite,
    ],
    languageOptions: {
      ecmaVersion: 2020,
      globals: globals.browser,
    },
  },
  eslintConfigPrettier, // ← ОСТАННІМ: вимикає правила ESLint, що конфліктують з Prettier
]);
```

Додаємо Prettier:

```bash
npm install -D prettier eslint-config-prettier
```

```json
// .prettierrc
{
  "singleQuote": true,
  "semi": true,
  "trailingComma": "all",
  "printWidth": 100
}
```

```json
// package.json → "scripts"
{
  "dev": "vite",
  "build": "tsc -b && vite build",
  "lint": "eslint .",
  "format": "prettier --write .",
  "format:check": "prettier --check ."
}
```

Форматування при збереженні у VS Code:

```jsonc
// .vscode/settings.json  (комітимо в репозиторій — налаштування для всієї команди)
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": "explicit"
  }
}
```

```bash
npm run lint
# src/features/movies/MovieList.tsx
#   12:6  warning  React Hook useEffect has a missing dependency: 'page'  react-hooks/exhaustive-deps
#   20:9  error    'unused' is assigned a value but never used           @typescript-eslint/no-unused-vars

# те саме в Oxlint:
# src/features/movies/MovieList.tsx:12:6: warning react-hooks(exhaustive-deps): React Hook useEffect has a missing dependency: 'page'
# src/features/movies/MovieList.tsx:20:9: warning eslint(no-unused-vars): Variable 'unused' is declared but never used.
```

> 💡 У командах `npm run lint` і `npm run build` часто запускають автоматично в GitHub Actions на кожен PR — PR з помилками не можна змерджити. Також популярні `husky` + `lint-staged` для перевірки перед кожним commit.

### 4. Змінні оточення у Vite

URL API, ключі публічних сервісів, «прапорці» фіч не варто «зашивати» в код — вони різні для розробки й production. Для цього є файли `.env`.

```bash
# .env  — загальні значення, можна комітити (без секретів!)
VITE_API_URL=https://api.tvmaze.com

# .env.local — локальні значення конкретного розробника, НЕ комітимо
VITE_TMDB_KEY=abc123
```

Правила Vite:

- у клієнтський код потрапляють **лише** змінні з префіксом `VITE_`;
- читаємо через `import.meta.env.VITE_API_URL`;
- після зміни `.env` перезапустіть `npm run dev`.

Типізація — у `src/vite-env.d.ts` (створіть, якщо файлу немає):

```ts
/// <reference types="vite/client" />

interface ImportMetaEnv {
  readonly VITE_API_URL: string;
  readonly VITE_TMDB_KEY?: string;
}

interface ImportMeta {
  readonly env: ImportMetaEnv;
}
```

```ts
// src/shared/lib/api.ts
const API_URL = import.meta.env.VITE_API_URL;

export async function getJson<T>(path: string, signal?: AbortSignal): Promise<T> {
  const res = await fetch(`${API_URL}${path}`, { signal });
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return res.json() as Promise<T>;
}

console.log(import.meta.env.MODE); // 'development' під час npm run dev, 'production' після build
```

> ⚠️ **Усе, що є у фронтенд-коді, — публічне.** Змінні `VITE_*` вбудовуються у JS-бандл, і будь-хто побачить їх у DevTools. Справжні секрети (паролі БД, приватні ключі) тримають лише на сервері.

> 💡 Додайте в репозиторій `.env.example` з назвами змінних без значень — так новий учасник команди знатиме, що налаштувати. Переконайтеся, що `.env.local` є в `.gitignore` (у шаблоні Vite там уже є `*.local`).

### 5. Дебаг: React DevTools і браузер

**React DevTools** додає у DevTools дві вкладки:

- **⚛️ Components** — дерево компонентів. Обираєте компонент — бачите його props, state, хуки, контекст. Значення можна **редагувати наживо** (наприклад, увімкнути `isLoading: true` і перевірити спінер). Іконка 👁 «знаходить» компонент на сторінці, `<>` — відкриває його вихідний код.
- **⚛️ Profiler** — записує, які компоненти рендерились і скільки часу це зайняло. У налаштуваннях можна увімкнути «Highlight updates when components render» — компоненти підсвічуються при кожному рендері.

Алгоритм пошуку бага:

1. **Прочитайте помилку повністю** — у консолі є назва файлу й номер рядка. Червоний текст TypeScript у терміналі `npm run dev` / `npm run build` — теж підказка.
2. **Відтворіть** баг стабільно: які кроки до нього ведуть?
3. **Перевірте дані:** у Components — чи правильні props/state? У **Network** — чи пішов запит, який статус, що повернув сервер?
4. **Зупиніть код:** `debugger;` у потрібному місці або breakpoint у вкладці **Sources** (клік на номер рядка). Дивіться значення змінних у момент виконання.
5. **Зменшуйте область пошуку:** закоментуйте частину коду, `console.log` до і після підозрілого місця.

```tsx
function CartTotal({ items }: { items: CartItem[] }) {
  // тимчасово: зупиняємо виконання, коли DevTools відкриті
  debugger;
  const total = items.reduce((sum, i) => sum + i.price * i.qty, 0);
  console.table(items); // красива таблиця в консолі
  return <b>{total} грн</b>;
}
```

> ⚠️ Не комітьте `debugger` і зайві `console.log` — ESLint можна налаштувати так, щоб він про це попереджав (`no-console`, `no-debugger`).

### 6. Стилізація: CSS Modules

| Спосіб | Плюси | Мінуси |
|---|---|---|
| Глобальний CSS (`index.css`) | Просто | Конфлікти назв класів між компонентами |
| **CSS Modules** (`*.module.css`) | Класи ізольовані, працює у Vite без налаштувань | Трохи більше файлів |
| Tailwind CSS | Швидко, без окремих CSS-файлів | Окремий синтаксис, потрібне налаштування |
| Inline `style={{...}}` | Для динамічних значень | Немає `:hover`, медіазапитів |

CSS Modules — оптимальний старт: звичайний CSS, але Vite перетворює назви класів на унікальні (`.card` → `.MovieCard_card_x7f2a`), тому вони не конфліктують.

```css
/* src/features/movies/components/MovieCard.module.css */
.card {
  border-radius: 12px;
  padding: 12px;
  box-shadow: 0 2px 8px rgb(0 0 0 / 0.1);
}

.title {
  font-size: 1.1rem;
  margin: 8px 0 0;
}

.favorite {
  outline: 2px solid gold;
}
```

```tsx
// src/features/movies/components/MovieCard.tsx
import styles from './MovieCard.module.css';

type MovieCardProps = { title: string; poster: string; isFavorite: boolean };

export function MovieCard({ title, poster, isFavorite }: MovieCardProps) {
  // кілька класів: склеюємо рядком; для складних умов є бібліотека clsx
  const className = isFavorite ? `${styles.card} ${styles.favorite}` : styles.card;

  return (
    <article className={className}>
      <img src={poster} alt={title} width={160} />
      <h3 className={styles.title}>{title}</h3>
    </article>
  );
}
```

> 💡 Завдяки `vite/client` TypeScript знає, що імпорт `*.module.css` повертає об'єкт з рядками — нічого додатково налаштовувати не треба.

### 7. Code review для React-PR: чек-лист

Code review — не пошук винних, а спосіб зробити код кращим і поділитися знаннями. Пишіть коментарі про **код**, а не про людину; пропонуйте рішення; відзначайте вдалі місця.

```
✅ Загальне
[ ] PR робить одну річ; назва й опис зрозумілі, є скріншот/GIF для UI-змін
[ ] Гілка актуальна з main, CI (lint, build) зелений
[ ] Немає закоментованого коду, debugger, зайвих console.log

✅ TypeScript
[ ] Немає any; props і стан типізовані
[ ] Відповіді API описані типами
[ ] Union-типи замість «магічних» рядків

✅ React
[ ] Компоненти невеликі (~до 150 рядків), одна відповідальність
[ ] У списках стабільний key (id, а не index, якщо список змінюється)
[ ] Немає дубльованого/похідного стану (урок 08)
[ ] useEffect лише для синхронізації із зовнішнім світом; є cleanup; правильні залежності (урок 09)
[ ] Стан не мутується (push, splice, присвоєння полям)
[ ] Логіка, що повторюється, винесена в custom hook (урок 11)

✅ UX і доступність
[ ] Є стани завантаження, помилки, порожнього списку
[ ] Кнопки — <button>, посилання — <a>; у картинок є alt; у полів є label
[ ] Працює на мобільній ширині

✅ Структура
[ ] Файли у правильних папках, назви за домовленістю
[ ] Абсолютні імпорти @/, немає циклічних залежностей
```

Приклади коментарів:

```
❌ «Це жахливо, переписуй»
✅ «Тут filteredMovies зберігається в useState і оновлюється в useEffect.
    Можна обчислити під час рендеру: const filtered = movies.filter(...) —
    менше коду і без зайвого рендеру. Що думаєш?»

✅ «nit: можна перейменувати data → movies, щоб було зрозуміліше»   (nit = дрібниця, не блокує merge)
✅ «👍 Класно, що винесла запити в useMovies — читається дуже легко»
```

### 8. Підготовка до стажування

#### README як візитівка

Рекрутер дивиться на проєкт 30 секунд. README має відповісти: що це, як виглядає, які технології, як запустити.

````markdown
# 🎬 MovieShelf

Каталог фільмів із пошуком, фільтрами та списком «Обране».

**Демо:** https://movieshelf.vercel.app

![Скріншот головної сторінки](./docs/screenshot.png)

## Можливості
- Пошук фільмів з debounce
- Фільтр за жанром, сортування за рейтингом
- «Обране» зберігається в localStorage

## Технології
React 19 · TypeScript · Vite · CSS Modules · TVmaze API

## Запуск локально
```bash
git clone https://github.com/username/movieshelf.git
cd movieshelf
npm install
cp .env.example .env.local
npm run dev
```

## Команда
- Олена Коваль — пошук, фільтри
- Андрій Мельник — сторінка фільму, обране
````

Також: закріпіть 2 найкращі проєкти в профілі GitHub (Pinned), заповніть фото й опис профілю, додайте посилання на LinkedIn.

#### Типові питання на співбесіді Junior / Intern

**JavaScript:** різниця `let`/`const`/`var`; `==` vs `===`; що таке closure; як працює event loop (microtasks vs macrotasks); `this` у стрілкових і звичайних функціях; Promise і `async/await`; `map` vs `forEach`; глибока і поверхнева копія об'єкта.

**TypeScript:** навіщо TS; `type` vs `interface`; `any` vs `unknown`; що таке generics; union і narrowing; utility types (`Partial`, `Pick`, `Omit`).

**React:** що таке віртуальний DOM і reconciliation; props vs state; навіщо `key`; чому стан не можна мутувати; контрольовані компоненти; коли запускається `useEffect` і що таке cleanup; `useRef` vs `useState`; що таке custom hook і правила хуків; prop drilling і Context.

**Git і команда:** `merge` vs `rebase`; як розв'язати конфлікт; що таке Pull Request і GitHub Flow.

<details>
<summary>Короткі відповіді на кілька React-питань (для тренування)</summary>

- **Virtual DOM / reconciliation:** React будує легке JS-дерево елементів, порівнює нове з попереднім і застосовує до справжнього DOM лише мінімальні зміни.
- **`key`:** допомагає React зрозуміти, який елемент списку додано, видалено чи переміщено; без стабільного key стан елементів може «переплутатися».
- **Чому не мутувати стан:** React порівнює стан за посиланням (`Object.is`); мутований об'єкт — те саме посилання, тож React не побачить змін.
- **`useEffect` cleanup:** функція, яку повертає ефект; викликається перед повторним запуском і при unmount, щоб прибрати таймери, підписки, скасувати запити.
- **`useRef` vs `useState`:** зміна ref не викликає рендер; для того, що бачить користувач, — state.

</details>

> 💡 Готуйтеся вголос: пояснення «своїми словами» другу або гумовій качці — найкращий тренажер.

## 🛠 Практика в класі

### Завдання 1. Наводимо лад у проєкті (20 хв)

Візьміть домашнє завдання уроку 11 або 12 (або стартовий проєкт від викладача):

1. Встановіть Prettier і `eslint-config-prettier` (з Oxlint — лише Prettier), додайте `.prettierrc`, скрипти `lint` і `format`, `.vscode/settings.json`.
2. Запустіть `npm run format` і `npm run lint`. Виправте всі помилки лінтера.
3. Налаштуйте alias `@` і замініть щонайменше 3 відносні імпорти.
4. Винесіть URL API в `.env` (`VITE_API_URL`), типізуйте в `vite-env.d.ts`, додайте `.env.example`.
5. Зробіть commit `chore: setup prettier, alias and env`.

**Очікуваний результат:** `npm run lint` і `npm run build` проходять без помилок; збереження файлу автоматично форматує код.

<details>
<summary>Рішення</summary>

Послідовність команд:

```bash
git switch -c chore/tooling
npm install -D prettier eslint-config-prettier @types/node   # з Oxlint: npm install -D prettier
# створюємо .prettierrc, .vscode/settings.json, .env, .env.example (вміст — див. теорію)
# редагуємо eslint.config.js (якщо ESLint), tsconfig.app.json, vite.config.ts, package.json
npm run format
npm run lint
npm run build
git add .
git commit -m "chore: setup prettier, alias and env"
git push -u origin chore/tooling
```

Перевірка alias: `import { useDebounce } from '@/shared/hooks/useDebounce';` — VS Code не підкреслює імпорт, `npm run build` збирає проєкт. Перевірка env: `console.log(import.meta.env.VITE_API_URL)` виводить значення з `.env`.

</details>

### Завдання 2. Детектив: знайдіть 4 баги (15 хв)

Компонент має показувати список фільмів, лічильник обраних і заголовок вкладки. Він «майже працює». Використайте React DevTools, консоль і чек-лист, щоб знайти й виправити 4 проблеми.

```tsx
import { useEffect, useState } from 'react';

type Movie = { id: number; title: string; isFavorite: boolean };

export function MovieBoard({ initial }: { initial: Movie[] }) {
  const [movies, setMovies] = useState(initial);
  const [favCount, setFavCount] = useState(0);

  useEffect(() => {
    setFavCount(movies.filter((m) => m.isFavorite).length);
  }, [movies]);

  useEffect(() => {
    document.title = `Обране: ${favCount}`;
  });

  const toggle = (id: number) => {
    const movie = movies.find((m) => m.id === id)!;
    movie.isFavorite = !movie.isFavorite;
    setMovies(movies);
  };

  return (
    <ul>
      {movies.map((m, index) => (
        <li key={index} onClick={() => toggle(m.id)}>
          {m.isFavorite ? '⭐' : '☆'} {m.title}
        </li>
      ))}
    </ul>
  );
}
```

<details>
<summary>Рішення</summary>

1. **Мутація стану** в `toggle`: змінюється існуючий об'єкт і передається той самий масив → React не бачить змін, клік «не працює». Виправлення — новий масив і новий об'єкт.
2. **Похідний стан** `favCount` через `useState` + `useEffect` → зайвий рендер. Обчислювати під час рендеру.
3. **Ефект без масиву залежностей** для `document.title` → запускається після кожного рендеру. Потрібно `[favCount]`.
4. **`key={index}`** для списку, який може змінюватися → використовувати `m.id`. Також клікабельний `<li>` недоступний з клавіатури — краще `<button>` всередині.

```tsx
import { useEffect, useState } from 'react';

type Movie = { id: number; title: string; isFavorite: boolean };

export function MovieBoard({ initial }: { initial: Movie[] }) {
  const [movies, setMovies] = useState(initial);
  const favCount = movies.filter((m) => m.isFavorite).length;

  useEffect(() => {
    document.title = `Обране: ${favCount}`;
  }, [favCount]);

  const toggle = (id: number) =>
    setMovies((prev) => prev.map((m) => (m.id === id ? { ...m, isFavorite: !m.isFavorite } : m)));

  return (
    <ul>
      {movies.map((m) => (
        <li key={m.id}>
          <button onClick={() => toggle(m.id)}>{m.isFavorite ? '⭐' : '☆'} {m.title}</button>
        </li>
      ))}
    </ul>
  );
}
```

</details>

### Завдання 3. Code review в парах (10 хв)

Обміняйтеся з сусідом посиланнями на PR з Завдання 1 (або на будь-який PR з ДЗ уроків 10–12). За чек-листом залиште щонайменше 3 коментарі: одне питання, одну пропозицію з прикладом коду, одну похвалу. Автор відповідає на коментарі й виправляє код окремим commit-ом.

<details>
<summary>Рішення</summary>

Приклад якісного review у GitHub (вкладка **Files changed** → «+» біля рядка → **Start a review**, у кінці — **Submit review** з варіантом *Comment* / *Approve* / *Request changes*):

- ❓ «Чому `useFetch` повертає `data` як `any`? Можна зробити `useFetch<T>` — тоді в `MovieList` буде підказка полів.»
- 💡 «Пропоную замість `key={i}` використати `key={movie.id}` — список фільтрується, і з індексом React може переплутати картки.»
- 👍 «Дуже охайний README зі скріншотом, одразу зрозуміло, що робить застосунок.»

</details>

## ❌ Типові помилки початківців

| Помилка | Чому це проблема | Як правильно |
|---|---|---|
| Усі компоненти в одній папці `src/` | Важко знайти код, конфлікти при командній роботі | Feature-based структура |
| Alias `@` налаштований лише в `tsconfig` або лише у `vite.config` | Або TS підкреслює, або збірка падає | Налаштувати обидва місця |
| Змінна в `.env` без префікса `VITE_` | `import.meta.env.API_URL === undefined` | `VITE_API_URL` |
| Не перезапустили dev-сервер після зміни `.env` | Старі значення | Перезапустити `npm run dev` |
| Секретний ключ у `VITE_*` або `.env.local` закомічений | Ключ публічний, його можуть використати | Секрети — лише на сервері; `.env.local` у `.gitignore` |
| Prettier і ESLint «сваряться» | Правила форматування конфліктують | `eslint-config-prettier` останнім у конфігу |
| Ігнорують попередження лінтера | Справжні баги (залежності ефектів) лишаються | Виправляти, а не вимикати |
| Комітять `debugger`, `console.log` | Сміття в production | Прибирати перед PR; правило `no-console` |
| Review у стилі «переписуй усе» | Демотивує, не допомагає | Конкретно, з прикладом, з повагою |
| README з шаблону Vite | Рекрутер не розуміє, що це за проєкт | Опис, скріншот, демо, технології, запуск |

## 🏠 Домашнє завдання (~4 год)

**Здача через GitHub Pull Request** у ваш найкращий React-проєкт з ДЗ уроків 10–12 (або в окремий репозиторій). Гілка `refactor/project-structure`, PR з описом змін «було → стало».

1. **Базовий — Інструменти (45 хв).** ESLint + Prettier + `.vscode/settings.json`; скрипти `lint`, `format`, `format:check`; `npm run lint` і `npm run build` без помилок.

2. **Середній — Структура та конфігурація (1 год 15 хв).** Переведіть проєкт на feature-based структуру (`app/`, `features/`, `shared/`); alias `@`; URL API у `.env` з типізацією та `.env.example`; щонайменше 2 компоненти стилізовані через CSS Modules.

3. **Середній — README-портфоліо (45 хв).** README за шаблоном з теорії: опис, скріншот/GIF, перелік можливостей, технології, інструкція запуску. Закріпіть репозиторій у профілі GitHub, заповніть профіль.

4. **Середній — Code review (30 хв).** Зробіть повноцінне review PR одногрупника (щонайменше 4 змістовні коментарі за чек-листом) і дайте посилання на нього в описі свого PR.

5. **⭐ Просунутий — Підготовка до співбесіди (45 хв).** У репозиторії `interview-prep` створіть файл `INTERVIEW.md` з відповідями своїми словами на 15 питань зі списку (по 5 з JS, TS, React) з невеликими прикладами коду. Бонус: налаштуйте GitHub Actions workflow, що запускає `npm ci`, `npm run lint` і `npm run build` на кожен PR.

**Критерії оцінювання (100 балів):**

- [ ] 20 — ESLint + Prettier налаштовані, лінтер і збірка проходять без помилок
- [ ] 20 — feature-based структура, послідовні назви файлів, alias `@` працює
- [ ] 10 — env-змінні з префіксом `VITE_`, типізовані, `.env.example`, секрети не закомічені
- [ ] 10 — CSS Modules використано коректно
- [ ] 15 — README з описом, скріншотом, технологіями та інструкцією запуску
- [ ] 15 — змістовне code review одногрупника
- [ ] 10 — PR з описом «було → стало», осмислені commits

## ❓ Питання для самоперевірки

1. У чому різниця між структурою «за типом файлів» і feature-based? Що потрапляє в `shared/`?
2. Які два файли треба змінити, щоб працював імпорт `@/shared/ui/Button`?
3. Чим ESLint відрізняється від Prettier? Навіщо `eslint-config-prettier`?
4. Як прочитати змінну оточення у Vite? Чому змінна `API_URL` (без префікса) недоступна?
5. Чи можна зберігати секретний API-ключ у `VITE_SECRET_KEY`? Чому?
6. Що можна дізнатися і змінити у вкладці Components React DevTools?
7. Як CSS Modules розв'язують проблему конфлікту назв класів?
8. Назвіть 5 пунктів, які ви перевіряєте під час review React-PR.
9. Що має бути в README проєкту для портфоліо?

<details>
<summary>Відповіді (для викладача)</summary>

1. «За типом» — `components/`, `hooks/`, `utils/` окремо; feature-based — усе для однієї фічі в одній папці. У `shared/` — перевикористовувані UI-компоненти, хуки, утиліти, що не залежать від конкретної фічі.
2. `tsconfig.app.json` (`paths`) і `vite.config.ts` (`resolve.alias`).
3. ESLint шукає помилки й погані практики, Prettier лише форматує. `eslint-config-prettier` вимикає правила ESLint, що конфліктують з Prettier.
4. `import.meta.env.VITE_NAME`. Vite передає в клієнтський код лише змінні з префіксом `VITE_`, щоб випадково не «злити» серверні змінні.
5. Ні: значення вбудовуються у JS-бандл і видимі будь-кому. Секрети — тільки на сервері.
6. Дерево компонентів, props, state, хуки, контекст; значення можна редагувати наживо, знайти компонент на сторінці та відкрити його код.
7. Vite генерує унікальні назви класів для кожного файлу `.module.css`, тому однакові назви в різних компонентах не конфліктують.
8. Наприклад: немає `any`; стабільні `key`; стан не мутується; немає похідного стану; `useEffect` з cleanup і правильними залежностями; є loading/error стани; немає `console.log`; PR має опис.
9. Назва й опис, посилання на демо, скріншот/GIF, можливості, технології, інструкція запуску, автори.

</details>

## 📚 Корисні ресурси

- [react.dev — React Developer Tools](https://react.dev/learn/react-developer-tools)
- [Vite — Env Variables and Modes](https://vite.dev/guide/env-and-mode)
- [Vite — resolve.alias](https://vite.dev/config/shared-options#resolve-alias)
- [Vite — CSS Modules](https://vite.dev/guide/features#css-modules)
- [ESLint — Configuration Files](https://eslint.org/docs/latest/use/configure/configuration-files)
- [typescript-eslint — Getting Started](https://typescript-eslint.io/getting-started/)
- [Prettier — Install](https://prettier.io/docs/install)
- [Chrome DevTools — Debug JavaScript](https://developer.chrome.com/docs/devtools/javascript)
- [GitHub Docs — Reviewing proposed changes in a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/reviewing-proposed-changes-in-a-pull-request)
- [GitHub Docs — Managing your profile README](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-github-profile/customizing-your-profile/managing-your-profile-readme)

**Наступний урок:** [14-final-project.md](14-final-project.md) — Фінальний проєкт: командна розробка та захист
