# Урок 14. Фінальний проєкт: командна розробка та захист

> **Модуль 2. TypeScript та Основи React** · Аудиторно: 2 год · Самостійно: 11 год

## 🎯 Мета уроку

Застосувати все, що вивчено в модулі, у справжньому командному проєкті: React 19 + TypeScript застосунок з API, розроблений командою з 2–4 людей за GitHub Flow (Issues, гілки, Pull Requests з review), розгорнутий в інтернеті й захищений перед викладачем. Цей проєкт — друга робота у вашому GitHub-портфоліо.

**Після уроку студент зможе:**

- розбивати продукт на задачі (Issues) і планувати роботу команди за milestones;
- працювати за GitHub Flow: гілка на задачу, Pull Request, code review, merge у `main`;
- спроєктувати дерево компонентів, типи даних і шар роботи з API;
- реалізувати застосунок із `useState`, `useEffect`, `useRef`, custom hooks, Context і типізованими компонентами;
- розгорнути застосунок на Vercel, Netlify або GitHub Pages;
- презентувати продукт і аргументовано відповідати на технічні питання про свій код.

## 📋 Передумови

- Уроки 01–13 цього модуля: TypeScript, React, хуки, типізація компонентів, структура проєкту, ESLint/Prettier.
- Модуль 1, уроки 09–12: Git, GitHub, гілки, конфлікти, Pull Requests.
- У кожного учасника: акаунт GitHub, налаштований Git, Node.js LTS, React DevTools.

## ⏱ План заняття (для викладача)

Аудиторні 2 години розділено на два заняття: **kickoff** на початку і **демо та захист** після 11 годин самостійної роботи.

| Час | Етап | Що робимо |
|---|---|---|
| **Заняття А — Kickoff (60 хв)** | | |
| 0:00–0:10 | Старт | Представлення специфікації, вимог, графіка milestones і критеріїв оцінювання |
| 0:10–0:20 | Команди | Формування команд (2–4 особи), вибір теми й ролей |
| 0:20–0:35 | Репозиторій | Створення репозиторію з Vite-шаблону, захист `main`, запрошення учасників, PR-шаблон |
| 0:35–0:55 | Планування | Дерево компонентів, `types.ts`, перші 10+ Issues з мітками та milestones |
| 0:55–1:00 | Підсумок | Кожна команда за 1 хв озвучує тему, ролі та першу задачу кожного учасника |
| **Заняття Б — Демо та захист (60 хв)** | | |
| 1:00–1:05 | Вступ | Порядок виступів, нагадування регламенту (демо 5 хв + питання 5 хв на команду) |
| 1:05–1:50 | Захист | Виступи команд: демо → огляд коду й PR → індивідуальні питання |
| 1:50–2:00 | Фінал | Зворотний зв'язок, оголошення результатів, поради щодо портфоліо та стажування |

> 💡 Для груп понад 4–5 команд викладач може проводити захист паралельно з асистентом або скоротити демо до 4 хв. Регламент оголошується на kickoff.

## 📖 Теорія

### 1. Специфікація фінального проєкту

**Що будуємо:** односторінковий (SPA) застосунок на **React 19 + TypeScript + Vite**, який отримує дані з публічного API, дає користувачу щось з ними робити (шукати, фільтрувати, зберігати, редагувати) і розгорнутий у публічному доступі.

**Команда:** 2–4 студенти. **Методологія:** GitHub Flow. **Час:** 11 годин самостійної роботи на кожного учасника.

Теми на вибір (або власна після погодження з викладачем):

| Тема | API (без ключа) | Ідеї функціоналу |
|---|---|---|
| 🎬 Каталог серіалів/фільмів | [TVmaze](https://www.tvmaze.com/api): `https://api.tvmaze.com/shows?page=0`, `/search/shows?q=`, `/shows/{id}` | Пошук, фільтр за жанром, сортування за рейтингом, сторінка деталей, «Обране» |
| ✅ Таск-менеджер | [DummyJSON todos](https://dummyjson.com/docs/todos) + `localStorage` | Проєкти, пріоритети, дедлайни, фільтри, перемикання статусів, статистика |
| 🍝 Книга рецептів | [DummyJSON recipes](https://dummyjson.com/docs/recipes) | Пошук, фільтр за кухнею/складністю, «Мої рецепти», список покупок |
| 🌦 Погода | [Open-Meteo](https://open-meteo.com/en/docs) + [Geocoding](https://open-meteo.com/en/docs/geocoding-api) | Пошук міста, прогноз на 7 днів, улюблені міста, одиниці °C/°F |
| 🌍 Країни світу | [REST Countries](https://restcountries.com/) | Пошук, фільтр за регіоном, порівняння країн, вікторина «вгадай столицю» |
| 🛍 Інтернет-магазин | [DummyJSON products](https://dummyjson.com/docs/products) | Каталог, категорії, пагінація, кошик, оформлення замовлення з валідацією |

### 2. Обов'язкові вимоги

Кожна вимога прив'язана до уроку модуля — на захисті вас можуть попросити показати, де саме вона реалізована.

| # | Вимога | Урок |
|---|---|---|
| 1 | TypeScript у `strict`-режимі, **жодного `any`**; типи для даних API в `types.ts` | 01–04 |
| 2 | Щонайменше 8 компонентів, props типізовані, списки зі стабільним `key` | 05–06 |
| 3 | `useState`: стан UI (фільтри, модалки, форми); немає дубльованого/похідного стану | 07–08 |
| 4 | Щонайменше одна контрольована форма з валідацією (пошук, створення задачі, оформлення замовлення) | 08 |
| 5 | `useEffect`: завантаження даних з **loading / error / empty** станами, cleanup, `AbortController` | 09 |
| 6 | `useRef`: щонайменше одне доречне використання (фокус, скрол, id таймера) | 10 |
| 7 | Щонайменше **2 власні custom hooks** (наприклад, `useFetch<T>`, `useDebounce`, `useLocalStorage<T>`) | 11 |
| 8 | Щонайменше один компонент, що розширює нативні props (`ComponentProps<'button'>`), і один generic-компонент **або** discriminated union props | 12 |
| 9 | Context з власним провайдером і хуком `useX()` (тема, обране, кошик, користувач) | 12 |
| 10 | Feature-based структура, alias `@`, ESLint + Prettier без помилок, env-змінна для URL API | 13 |
| 11 | Адаптивна верстка (працює на ширині 375px), CSS Modules або інший спосіб ізоляції стилів | 13 |
| 12 | README за шаблоном з уроку 13 + посилання на демо | 13 |
| 13 | Деплой на Vercel / Netlify / GitHub Pages | 14 |

**Бонуси (до +10 балів):** React Router з кількома сторінками; 3+ тести з Vitest; GitHub Actions з `lint` і `build` на кожен PR; темна тема; доступність (навігація з клавіатури, `aria-*`).

### 3. Робочий процес команди: GitHub Flow

```
main (завжди робочий, захищений)
 │
 ├── feature/12-search-bar ──── PR #15 ── review ✅ ── merge ──┐
 ├── feature/13-movie-card ──── PR #16 ── review ✅ ── merge ──┤
 └── fix/21-empty-state ─────── PR #24 ── review ✅ ── merge ──┘
```

Правила команди:

1. **Ніхто не пушить напряму в `main`.** Увімкніть захист: *Settings → Branches → Add branch ruleset* (або *Branch protection rule*) для `main`: «Require a pull request before merging», «Require approvals: 1».
2. **Одна задача = одне Issue = одна гілка = один PR.** Назва гілки містить номер Issue: `feature/12-search-bar`.
3. **PR закриває Issue:** в описі пишемо `Closes #12` — після merge Issue закриється автоматично.
4. **Кожен PR переглядає інший учасник** за чек-листом з уроку 13. Автор не мерджить без approve.
5. **Маленькі PR** (до ~300 рядків змін) — їх легко рев'ювити.
6. **Перед початком роботи** — оновити `main`: `git switch main && git pull`, потім `git switch -c feature/...`.
7. **Commit-повідомлення** за Conventional Commits: `feat: add movie search`, `fix: handle empty results`, `chore: setup eslint`, `refactor: extract useFetch`.

Шаблон PR (файл `.github/pull_request_template.md` у репозиторії):

```markdown
## Що зроблено
-

## Як перевірити
1.

## Скріншот / GIF

## Чек-лист
- [ ] `npm run lint` і `npm run build` без помилок
- [ ] Немає `any`, `console.log`, `debugger`
- [ ] Є loading / error / empty стани (якщо є запити)

Closes #
```

**Ролі** (кожен учасник обов'язково пише код — ролі лише додають відповідальність):

| Роль | Додаткова відповідальність |
|---|---|
| Team Lead | Розподіляє Issues, слідкує за milestones, проводить короткі синки |
| Tech Lead | Структура проєкту, типи, налаштування ESLint/Prettier/alias, вирішує технічні суперечки |
| UI Lead | Дизайн, UI-кіт у `shared/ui`, адаптивність |
| QA / Release | Перевіряє PR вручну, стежить за деплоєм, пише README |

У команді з 2 людей ролі поєднуються.

### 4. Планування: від ідеї до Issues

**Крок 1. Користувацькі сценарії (user stories).** «Як користувач, я хочу знайти серіал за назвою, щоб швидко подивитися його опис».

**Крок 2. Дерево компонентів.**

```
App
├── ThemeProvider / FavoritesProvider   (Context)
├── Header ── SearchBar (useRef: фокус по "/"), ThemeToggle, FavoritesBadge
├── ShowsPage
│   ├── Filters (жанр, сортування — контрольовані поля)
│   ├── List<Show> ── ShowCard (Button з ComponentProps)
│   └── Pagination
└── ShowDetailsModal (useRef: фокус, Escape)
```

**Крок 3. Типи даних** — до того, як писати компоненти:

```ts
// src/features/shows/types.ts
export type Show = {
  id: number;
  name: string;
  genres: string[];
  premiered: string | null;
  rating: { average: number | null };
  image: { medium: string; original: string } | null;
  summary: string | null; // HTML-рядок
};

export type SearchResult = { score: number; show: Show };

export type SortBy = 'name' | 'rating' | 'premiered';
```

**Крок 4. Шар API і хуки:**

```ts
// src/features/shows/api.ts
import type { SearchResult, Show } from './types';

const API_URL = import.meta.env.VITE_API_URL; // https://api.tvmaze.com

export function showsListUrl(page: number): string {
  return `${API_URL}/shows?page=${page}`;
}

export function searchShowsUrl(query: string): string {
  return `${API_URL}/search/shows?q=${encodeURIComponent(query)}`;
}

// хелпер, щоб витягнути серіали з результату пошуку
export const toShows = (results: SearchResult[]): Show[] => results.map((r) => r.show);
```

```tsx
// src/features/shows/components/ShowsPage.tsx — як це збирається разом
import { useState } from 'react';
import { useDebounce } from '@/shared/hooks/useDebounce';
import { useFetch } from '@/shared/hooks/useFetch';
import { List } from '@/shared/ui/List';
import { searchShowsUrl, showsListUrl, toShows } from '../api';
import type { SearchResult, Show } from '../types';
import { ShowCard } from './ShowCard';

export function ShowsPage() {
  const [query, setQuery] = useState('');
  const debounced = useDebounce(query.trim(), 400);
  const isSearching = debounced.length >= 2;

  const list = useFetch<Show[]>(isSearching ? null : showsListUrl(0));
  const search = useFetch<SearchResult[]>(isSearching ? searchShowsUrl(debounced) : null);

  const { isLoading, error } = isSearching ? search : list;
  const shows = isSearching ? toShows(search.data ?? []) : (list.data ?? []).slice(0, 24);

  return (
    <main>
      <input value={query} onChange={(e) => setQuery(e.target.value)} placeholder="Пошук серіалу" />
      {isLoading && <p>Завантаження...</p>}
      {error && <p role="alert">Помилка: {error}</p>}
      {!isLoading && !error && (
        <List items={shows} getKey={(s) => s.id} renderItem={(s) => <ShowCard show={s} />} emptyText="Нічого не знайдено" />
      )}
    </main>
  );
}
```

> ⚠️ Поле `summary` у TVmaze містить HTML (`<p>...</p>`). Не вставляйте його через `dangerouslySetInnerHTML` без потреби — простіше прибрати теги: `summary?.replace(/<[^>]+>/g, '')`.

**Крок 5. Issues.** Кожне Issue — конкретний результат, який можна перевірити:

```
#1  chore: init Vite react-ts, ESLint, Prettier, alias @, .env       [setup]      M0
#2  chore: PR template, README draft, branch protection            [setup]      M0
#3  feat: types.ts і api.ts для TVmaze                              [feature]    M1
#4  feat: shared/ui — Button, TextField, Card, List<T>             [ui]         M1
#5  feat: хуки useFetch<T>, useDebounce                             [feature]    M1
#6  feat: ShowsPage — список серіалів з loading/error/empty         [feature]    M2
#7  feat: пошук з debounce                                          [feature]    M2
#8  feat: фільтр за жанром і сортування                             [feature]    M2
#9  feat: модалка деталей серіалу (useRef: фокус, Escape)          [feature]    M2
#10 feat: FavoritesContext + useLocalStorage                       [feature]    M3
#11 feat: ThemeContext, темна тема                                  [ui]         M3
#12 fix: адаптивність 375px                                        [bug]        M4
#13 chore: деплой на Vercel, посилання в README                    [release]    M4
```

Мітки (labels): `setup`, `feature`, `ui`, `bug`, `release`. Milestones у GitHub: *Issues → Milestones → New milestone* (M0–M5 з датами). Для наочності створіть дошку **GitHub Projects** з колонками *Todo / In progress / In review / Done*.

### 5. Графік milestones (11 годин самостійної роботи)

| Milestone | Години | Результат | Перевірка |
|---|:---:|---|---|
| **M0. Setup** | 1 | Репозиторій, захист `main`, ESLint/Prettier, alias, `.env`, PR-шаблон, усі учасники зробили перший PR | Кожен має змерджений PR |
| **M1. Каркас** | 2 | `types.ts`, `api.ts`, UI-кіт у `shared/ui`, `useFetch<T>`, макет сторінок із заглушками | Застосунок запускається, показує дані з API |
| **M2. Основний функціонал** | 3 | Список, пошук, фільтри, деталі, форма з валідацією, всі стани завантаження | Сценарії з user stories працюють |
| **M3. Хуки та Context** | 2 | Custom hooks, Context, `useRef`-фічі, рефакторинг дубльованої логіки | Виконано вимоги 6–9 |
| **M4. Полірування і деплой** | 2 | Адаптивність, CSS, README, деплой, виправлення багів, бонуси | Посилання на демо працює |
| **M5. Підготовка до захисту** | 1 | Сценарій демо, розподіл, хто що показує, відповіді на питання для захисту | Репетиція виступу |
| **Разом** | **11** | | |

> 💡 Тримайте `main` робочим у будь-який момент. Якщо до дедлайну щось не встигаєте — краще менше функцій, але без багів.

### 6. Деплой

Перед деплоєм переконайтеся, що `npm run build` проходить локально: хмара запускає ту саму команду.

**Vercel (найпростіше):**

1. Увійдіть на [vercel.com](https://vercel.com) через GitHub → *Add New → Project* → оберіть репозиторій.
2. Framework Preset визначиться як **Vite** (build: `npm run build`, output: `dist`).
3. *Environment Variables*: додайте `VITE_API_URL` (з `.env.local` — не комітиться!).
4. *Deploy*. Кожен merge у `main` автоматично оновлює сайт, а кожен PR отримує **preview-посилання** — зручно для review.

**Netlify:** *Add new site → Import an existing project* → GitHub → build command `npm run build`, publish directory `dist`, змінні оточення в *Site configuration → Environment variables*.

**GitHub Pages:** сайт буде за адресою `https://username.github.io/repo-name/`, тому у `vite.config.ts` треба вказати `base`:

```ts
export default defineConfig({
  base: '/repo-name/', // назва вашого репозиторію
  plugins: [react()],
  // ...alias з уроку 13
});
```

Додайте workflow і в *Settings → Pages → Source* оберіть **GitHub Actions**:

```yaml
# .github/workflows/deploy.yml
name: Deploy to GitHub Pages

on:
  push:
    branches: [main]

permissions:
  contents: read
  pages: write
  id-token: write

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
      - run: npm ci
      - run: npm run build
        env:
          VITE_API_URL: ${{ vars.VITE_API_URL }} # Settings → Secrets and variables → Actions → Variables
      - uses: actions/configure-pages@v5
      - uses: actions/upload-pages-artifact@v3
        with:
          path: ./dist
      - id: deployment
        uses: actions/deploy-pages@v4
```

> ⚠️ Якщо після деплою біла сторінка — відкрийте консоль: найчастіше це 404 на JS-файли через неправильний `base` (GitHub Pages) або відсутня змінна оточення.

### 7. Формат демо та захисту

На кожну команду — **10 хвилин**:

1. **Демо (5 хв).** Відкриваємо **задеплоєну** версію (не localhost!). Розповідаємо сценарій як історію користувача: «Я шукаю серіал → фільтрую → відкриваю деталі → додаю в обране → перезавантажую сторінку — обране на місці». Показуємо стани завантаження й помилки (DevTools → Network → Offline). Кожен учасник показує свою частину.
2. **Код і процес (2 хв).** Структура папок, один цікавий custom hook, сторінка Pull Requests з review, дошка Issues/Projects.
3. **Питання (3 хв).** Викладач ставить **індивідуальні** питання кожному учаснику про код, який він писав (див. «Питання для самоперевірки»). Щоб отримати індивідуальні бали, кожен має вміти пояснити свої PR.

Чек-лист перед захистом:

- [ ] Демо-посилання відкривається в режимі інкогніто
- [ ] README містить опис, скріншот, посилання на демо, технології, авторів
- [ ] `main` збирається; усі PR змерджено або закрито
- [ ] Відрепетирували демо з таймером
- [ ] Є план Б: запис екрана (GIF/відео) на випадок проблем з інтернетом

## 🛠 Практика в класі

### Завдання 1. Команда і репозиторій (15 хв, заняття А)

1. Об'єднайтеся в команду, оберіть тему й ролі.
2. Tech Lead створює проєкт і репозиторій, решта — клонують.
3. Налаштуйте захист `main` (PR + 1 approval) і додайте учасників як Collaborators.
4. Додайте PR-шаблон. **Кожен** учасник створює гілку, додає себе в розділ «Команда» в README і відкриває PR; інший учасник робить review і merge.

<details>
<summary>Рішення</summary>

```bash
# Tech Lead
npm create vite@latest movie-shelf -- --template react-ts
cd movie-shelf
npm install
git init
git add .
git commit -m "chore: init vite react-ts"
git branch -M main
git remote add origin https://github.com/team-name/movie-shelf.git
git push -u origin main
```

На GitHub: *Settings → Collaborators → Add people*; *Settings → Branches* — правило для `main` з «Require a pull request before merging» і «Require approvals: 1».

```bash
# Кожен учасник
git clone https://github.com/team-name/movie-shelf.git
cd movie-shelf
npm install
git switch -c docs/add-olena-to-readme
# редагуємо README.md
git add README.md
git commit -m "docs: add Olena to team section"
git push -u origin docs/add-olena-to-readme
# на GitHub: Compare & pull request → описуємо → призначаємо reviewer
```

Конфлікти в README при паралельних PR — нормальна ситуація і хороше тренування (урок 11 модуля 1): `git switch main && git pull && git switch <гілка> && git merge main`, розв'язати конфлікт, commit, push.

</details>

### Завдання 2. Дерево компонентів і типи (15 хв, заняття А)

На папері або в [Excalidraw](https://excalidraw.com/) намалюйте дерево компонентів: де живе який стан, які дані йдуть через props, що — через Context. Опишіть `types.ts` для своєї теми: зробіть запит до API в браузері, подивіться на JSON і опишіть лише поля, які вам потрібні.

<details>
<summary>Рішення</summary>

Приклад для теми «Таск-менеджер»:

```ts
// src/features/tasks/types.ts
export type Priority = 'low' | 'medium' | 'high';
export type TaskStatus = 'todo' | 'in-progress' | 'done';

export type Task = {
  id: number;
  title: string;
  priority: Priority;
  status: TaskStatus;
  dueDate: string | null; // ISO-рядок
  projectId: number;
};

export type Project = { id: number; name: string; color: string };

export type TaskFilters = {
  status: TaskStatus | 'all';
  priority: Priority | 'all';
  query: string;
};

// відповідь DummyJSON /todos
export type TodosResponse = {
  todos: { id: number; todo: string; completed: boolean; userId: number }[];
  total: number;
  skip: number;
  limit: number;
};
```

Розподіл стану: `TasksProvider` (Context + `useReducer`) — масив задач, синхронізація з `localStorage`; `TaskFilters` у `TasksPage` (`useState`), відфільтрований список — похідне значення; `NewTaskForm` — локальний стан полів і валідація; `useRef` — фокус у поле назви після додавання задачі.

</details>

### Завдання 3. Backlog з Issues (20 хв, заняття А)

Створіть щонайменше 12 Issues з мітками, розподіліть їх за milestones M0–M4 і призначте виконавців так, щоб кожен учасник мав задачі в кожному milestone. Перше Issue кожного учасника має бути маленьким (до 1 години).

<details>
<summary>Рішення</summary>

Див. приклад списку Issues у теорії (розділ 4, крок 5). Добре Issue має:

```markdown
**Назва:** feat: пошук серіалів з debounce

**Опис:** Як користувач, я хочу шукати серіал за назвою, щоб швидко знайти потрібний.

**Критерії прийняття:**
- [ ] Поле пошуку в Header, контрольоване
- [ ] Запит лише при ≥ 2 символах, через 400 мс після останньої літери (useDebounce)
- [ ] Попередній запит скасовується (AbortController)
- [ ] Показуються стани "Завантаження", "Помилка", "Нічого не знайдено"

**Мітки:** feature · **Milestone:** M2 · **Виконавець:** @olena
```

</details>

## ❌ Типові помилки початківців

| Помилка | Чому це проблема | Як правильно |
|---|---|---|
| Усі пушать у `main` | Зламаний `main`, конфлікти, немає review | Захист `main`, лише через PR |
| Один учасник робить усе | Інші не можуть захистити свій внесок | Розподіл Issues; кожен має PR у кожному milestone |
| Величезні PR на 2000 рядків | Review неможливе, конфлікти | Маленькі PR, одна задача — один PR |
| Почали з дизайну, а не з типів і API | Компоненти переписуються кілька разів | Спершу `types.ts`, `api.ts`, каркас |
| Робота «в останню ніч» | Немає часу на review, деплой, виправлення | Дотримуватися milestones |
| Деплой у день захисту | Біла сторінка, неправильний `base`, немає env | Деплой у M4, перевірка в інкогніто |
| Ключ API в репозиторії | Публічний ключ, можуть заблокувати | `.env.local` + змінні в налаштуваннях хостингу |
| Немає loading/error станів | Користувач бачить порожній екран | Три стани для кожного запиту |
| Не можуть пояснити свій код | Індивідуальна оцінка знижується | Кожен пише і розуміє свій код; ревʼю чужого коду |
| `any` «тимчасово, потім виправимо» | Тимчасове стає постійним | Описати тип одразу, хоча б мінімальний |

## 🏠 Домашнє завдання (~11 год)

**Фінальний проєкт** за специфікацією з цього уроку. Робота — в командному репозиторії на GitHub за GitHub Flow, з дотриманням графіка milestones (розділ 5).

1. **Базовий рівень (обов'язково для зарахування):** виконано вимоги 1–7 і 10–13 з таблиці обов'язкових вимог; кожен учасник має щонайменше 3 змерджені PR з review.
2. **Середній рівень:** додатково виконано вимоги 8–9 (типізовані компоненти та Context), кожен PR має опис, скріншот і посилання на Issue.
3. **⭐ Просунутий рівень:** додатково 2+ бонуси (React Router, тести Vitest, GitHub Actions CI, темна тема, доступність).

**Здача:** за 24 години до захисту надішліть викладачу посилання на репозиторій і демо. Після дедлайну в `main` можна мерджити лише виправлення критичних багів.

**Критерії оцінювання (100 балів + до 10 бонусних):**

*Командна частина (60 балів)*

- [ ] 15 — функціональність: сценарії працюють, є loading / error / empty стани, валідація форми
- [ ] 15 — React: коректне використання `useState`, `useEffect` (cleanup, `AbortController`), `useRef`, 2+ custom hooks, Context
- [ ] 10 — TypeScript: `strict`, немає `any`, типи API, розширення нативних props, generic або discriminated union
- [ ] 10 — якість коду: feature-based структура, ESLint/Prettier без помилок, немає дубльованого стану і мутацій
- [ ] 5 — UI/UX: адаптивність (375px), охайний вигляд, доступність базового рівня
- [ ] 5 — деплой працює, README за шаблоном

*Процес (15 балів)*

- [ ] 5 — Issues з мітками та milestones, дошка Projects
- [ ] 5 — усі зміни через PR з описом і `Closes #N`, захищений `main`
- [ ] 5 — змістовні code review (коментарі, виправлення за коментарями)

*Індивідуальна частина (25 балів, для кожного учасника окремо)*

- [ ] 10 — особистий внесок: PR у кожному milestone, помітна частина функціоналу
- [ ] 15 — захист: пояснює свій код, відповідає на технічні питання

*Бонус (до +10):* React Router, тести, CI, темна тема, доступність, оригінальна ідея.

## ❓ Питання для самоперевірки

Ці питання викладач ставить на захисті. Готуйтеся відповідати на прикладі **вашого** коду.

1. Покажіть, де у вашому проєкті завантажуються дані. Як обробляються стани завантаження, помилки й порожнього результату?
2. Що станеться, якщо користувач швидко змінить пошуковий запит кілька разів? Як ви запобігли race condition?
3. Покажіть свій custom hook. Чому ця логіка винесена в хук? Що він повертає — tuple чи об'єкт — і чому?
4. Де ви використали `useRef`? Чому там не підходить `useState`?
5. Які дані зберігаються в Context? Чому не передали їх через props? Що станеться, якщо використати хук поза провайдером?
6. Покажіть тип відповіді API. Чи гарантує TypeScript, що сервер повернув саме такі дані?
7. Покажіть компонент, що розширює нативні props, або generic-компонент. Навіщо це потрібно?
8. Чи є у вас похідні значення (відфільтрований список, суми)? Чому вони не зберігаються в `useState`?
9. Опишіть шлях вашої задачі від Issue до `main`. Який коментар з code review був найкориснішим?
10. Як працює ваш деплой? Як передаються змінні оточення? Що б ви покращили, якби був ще тиждень?

<details>
<summary>Відповіді (для викладача)</summary>

Очікувані тези у відповідях (оцінюється розуміння саме свого коду):

1. `useEffect` (часто всередині `useFetch<T>`), `async`-функція всередині ефекту, перевірка `res.ok`, `try/catch` зі звуженням `unknown`, окремі гілки рендеру для `isLoading`, `error`, порожнього масиву.
2. Debounce зменшує кількість запитів; `AbortController` у cleanup скасовує попередній запит (або прапорець `ignore`), тому стара відповідь не перезапише нову.
3. Логіка повторювалася / робила компонент громіздким; назва `useX`, правила хуків; tuple — для 2 значень і зручного перейменування, об'єкт — для 3+ значень.
4. Фокус/скрол (DOM), id таймера, попереднє значення — їх зміна не повинна викликати рендер і не показується на екрані.
5. Глобальні дані (обране, тема, кошик) потрібні в компонентах на різних рівнях — уникаємо prop drilling; `createContext<T | null>(null)` + хук, що кидає помилку поза провайдером.
6. Тип описано в `types.ts` лише для потрібних полів; TypeScript перевіряє лише під час компіляції, відповідь сервера — це твердження (`as`/анотація); для runtime-перевірки — бібліотеки на кшталт Zod.
7. `ComponentProps<'button'> & {...}` — підтримка всіх нативних атрибутів без ручного переліку; generic `List<T>` — один компонент для різних типів даних з точною типізацією `renderItem`.
8. Похідні значення обчислюються під час рендеру, щоб мати єдине джерело правди і не розсинхронізувати стан.
9. Issue → гілка `feature/N-...` → commits → PR з `Closes #N` → review → виправлення → approve → merge → автоматичний деплой.
10. Хостинг збирає `npm run build` з `main`; `VITE_*` змінні задані в налаштуваннях хостингу/GitHub Variables; очікується рефлексія: тести, роутинг, кешування запитів, доступність.

</details>

## 📚 Корисні ресурси

- [GitHub Docs — GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow)
- [GitHub Docs — About issues](https://docs.github.com/en/issues/tracking-your-work-with-issues/about-issues)
- [GitHub Docs — About milestones](https://docs.github.com/en/issues/using-labels-and-milestones-to-track-work/about-milestones)
- [GitHub Docs — Linking a pull request to an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue)
- [GitHub Docs — About protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
- [GitHub Docs — About Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects)
- [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)
- [Vite — Deploying a Static Site](https://vite.dev/guide/static-deploy)
- [Vercel — Vite on Vercel](https://vercel.com/docs/frameworks/frontend/vite)
- [Netlify Docs](https://docs.netlify.com/)
- [GitHub Docs — GitHub Pages](https://docs.github.com/en/pages)
- [react.dev — Thinking in React](https://react.dev/learn/thinking-in-react)

**Наступний урок:** [Огляд курсу (README)](../README.md) — це завершальний урок модуля й курсу. Вітаємо: у вашому GitHub тепер два проєкти для портфоліо! 🎉
