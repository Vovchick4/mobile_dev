# Урок 10. GitHub: віддалені репозиторії

> **Модуль 1. Фундамент JavaScript та Git** · Аудиторно: 2 год · Самостійно: 4 год

## 🎯 Мета уроку

Підключити локальний Git до GitHub: безпечно авторизуватися через SSH-ключ, відправляти та отримувати зміни, оформити репозиторій README-файлом і опублікувати JS-сторінку в інтернеті через GitHub Pages. **З цього уроку всі домашні завдання здаються через GitHub.**

**Після уроку студент зможе:**

- пояснити, що таке віддалений репозиторій (remote) і як він пов'язаний з локальним;
- згенерувати SSH-ключ і додати його до GitHub-акаунта;
- підключити remote і синхронізувати код командами `push`, `pull`, `fetch`, `clone`;
- оформити `README.md` за допомогою Markdown;
- опублікувати HTML/JS-сторінку через GitHub Pages;
- здати домашнє завдання посиланням на GitHub-репозиторій.

## 📋 Передумови

- Урок 09: налаштований Git, локальний репозиторій `js-homework` з комітами.
- Email, до якого є доступ (для реєстрації на GitHub).
- Смартфон із застосунком-автентифікатором (Google Authenticator, Microsoft Authenticator тощо) — для двофакторної автентифікації.

## ⏱ План заняття (для викладача)

| Час | Етап | Що робимо |
|---|---|---|
| 0:00–0:10 | Вступ | Local vs remote, навіщо GitHub; перевіряємо, що всі мають акаунт |
| 0:10–0:30 | Налаштування + Практика 1 | SSH-ключ: генерація, додавання на GitHub, перевірка |
| 0:30–0:50 | Теорія + Практика 2 | Створення репозиторію, `remote`, перший `push` |
| 0:50–1:10 | Теорія + Практика 3 | `clone`, `pull`, `fetch`, зміна на GitHub → `pull` |
| 1:10–1:25 | Теорія | README.md і Markdown |
| 1:25–1:50 | Практика 4 | Публікація сторінки на GitHub Pages |
| 1:50–2:00 | Підсумки | Правила здачі ДЗ через GitHub, пояснення домашнього завдання |

## 📖 Теорія

### 1. Локальний і віддалений репозиторій

На минулому уроці історія комітів жила лише на вашому комп'ютері. Зламався ноутбук — зникла історія. **Віддалений репозиторій** (remote) — копія репозиторію на сервері (у нас — GitHub).

Аналогія: локальний репозиторій — це ваш **зошит**, remote — **спільна дошка в класі**. Ви пишете в зошиті (коміти), а потім переносите записи на дошку (`push`). Однокласники переписують із дошки собі (`pull`).

```
   Ваш комп'ютер                          GitHub
 ┌────────────────┐     git push     ┌────────────────┐
 │  локальний     │  ─────────────►  │   remote       │
 │  репозиторій   │                  │   (origin)     │
 │                │  ◄─────────────  │                │
 └────────────────┘  git pull/fetch  └────────────────┘
                       git clone (перший раз)
```

### 2. Акаунт на GitHub

1. Зареєструйтесь на [github.com](https://github.com/signup).
2. **Username** обирайте професійний: `olena-koval`, `okoval-dev` — його бачитимуть роботодавці. Не `kitty_2007_xx`.
3. Увімкніть **двофакторну автентифікацію** (Settings → Password and authentication → Two-factor authentication). GitHub вимагає її від усіх, хто публікує код.
4. Заповніть профіль: ім'я, фото, коротке bio («Junior Frontend Developer | JavaScript, React»).

> 💡 GitHub-профіль — це ваше портфоліо. На співбесіді на стажування його відкривають першим. Зелені квадратики активності (contribution graph) — плюс.

### 3. HTTPS чи SSH?

Коли ви робите `push`, GitHub має переконатися, що це справді ви. Є два способи:

| | HTTPS | SSH |
|---|---|---|
| Адреса репозиторію | `https://github.com/user/repo.git` | `git@github.com:user/repo.git` |
| Авторизація | Логін + Personal Access Token (пароль від акаунта **не підходить**) | Пара ключів, налаштовується один раз |
| Зручність | Токен треба зберігати / вводити | Після налаштування — без паролів |

У курсі використовуємо **SSH**. Аналогія: SSH-ключ — це пара «замок + ключ». **Публічний ключ** (`.pub`, замок) ви віддаєте GitHub — його не страшно показувати. **Приватний ключ** (ключ від замка) лежить лише на вашому комп'ютері і **нікому не передається**.

### 4. Налаштування SSH-ключа

Команди однакові для macOS, Linux і **Git Bash** у Windows.

**Крок 1. Перевірити, чи вже є ключ:**

```bash
ls ~/.ssh
# Якщо бачите id_ed25519 і id_ed25519.pub — ключ уже є, переходьте до кроку 3
```

**Крок 2. Згенерувати новий ключ** (email — той самий, що на GitHub):

```bash
ssh-keygen -t ed25519 -C "olena.koval@example.com"
# Enter file in which to save the key (/home/olena/.ssh/id_ed25519): [Enter]
# Enter passphrase (empty for no passphrase): [введіть пароль для ключа або Enter]
# Enter same passphrase again: [повторіть]
# Your identification has been saved in /home/olena/.ssh/id_ed25519
# Your public key has been saved in /home/olena/.ssh/id_ed25519.pub
```

**Крок 3. Додати ключ в ssh-agent** (щоб не вводити passphrase щоразу):

```bash
eval "$(ssh-agent -s)"
# Agent pid 12345
ssh-add ~/.ssh/id_ed25519
```

> 💡 На macOS для збереження passphrase у Keychain використовуйте `ssh-add --apple-use-keychain ~/.ssh/id_ed25519` (детально — у документації GitHub за посиланням у ресурсах).

**Крок 4. Скопіювати публічний ключ:**

```bash
cat ~/.ssh/id_ed25519.pub
# ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAI... olena.koval@example.com
```

Скопіюйте **весь** рядок. (Windows/Git Bash: `clip < ~/.ssh/id_ed25519.pub`, macOS: `pbcopy < ~/.ssh/id_ed25519.pub` — одразу в буфер обміну.)

**Крок 5. Додати ключ на GitHub:** аватар → **Settings** → **SSH and GPG keys** → **New SSH key** → Title: «Мій ноутбук», Key type: Authentication Key → вставити ключ → **Add SSH key**.

**Крок 6. Перевірити з'єднання:**

```bash
ssh -T git@github.com
# The authenticity of host 'github.com (...)' can't be established.
# ED25519 key fingerprint is SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU.
# Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
# Hi olena-koval! You've successfully authenticated, but GitHub does not provide shell access.
```

> ⚠️ Перед тим як писати `yes`, звірте відбиток (fingerprint) з офіційним списком GitHub: [docs.github.com — GitHub's SSH key fingerprints](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints).

> ⚠️ Ніколи не відправляйте нікому файл **без** `.pub` (`id_ed25519`) — це ваш приватний ключ. Не комітьте його в репозиторій.

### 5. Створюємо репозиторій на GitHub і підключаємо remote

1. На GitHub: **+** → **New repository**.
2. Repository name: `js-homework`, Public.
3. **Не** ставте галочки «Add a README», «.gitignore», «license» — у нас уже є локальний репозиторій з історією.
4. **Create repository** → оберіть вкладку **SSH** і скопіюйте адресу.

У терміналі, в папці локального репозиторію:

```bash
git remote add origin git@github.com:olena-koval/js-homework.git
git remote -v
# origin  git@github.com:olena-koval/js-homework.git (fetch)
# origin  git@github.com:olena-koval/js-homework.git (push)

git push -u origin main
# Enumerating objects: 24, done.
# ...
# To github.com:olena-koval/js-homework.git
#  * [new branch]      main -> main
# branch 'main' set up to track 'origin/main'.
```

- `origin` — загальноприйнята назва основного remote (лише «прізвисько» для довгої адреси).
- `-u` (`--set-upstream`) — зв'язує локальну `main` з `origin/main`. Робиться **один раз**; далі достатньо просто `git push`.

Оновіть сторінку репозиторію на GitHub — ваші файли й історія комітів там.

### 6. `push`, `pull`, `fetch`, `clone`

| Команда | Що робить | Аналогія |
|---|---|---|
| `git push` | Відправляє ваші нові коміти на remote | Переписати з зошита на дошку |
| `git fetch` | Завантажує нові коміти з remote, але **не змінює** ваші файли | Сфотографувати дошку, але поки не переписувати |
| `git pull` | `fetch` + об'єднання змін з вашою гілкою | Сфотографувати і одразу переписати в зошит |
| `git clone <url>` | Завантажує весь репозиторій з історією в нову папку (одноразово) | Отримати копію всього зошита |

```bash
# Щоденний цикл
git pull                      # 1. Забрати свіжі зміни
# ...працюємо, комітимо...
git push                      # 2. Відправити свої коміти

# Подивитися, що нового на remote, нічого не змінюючи
git fetch
git status
# Your branch is behind 'origin/main' by 2 commits, and can be fast-forwarded.
git log --oneline main..origin/main   # які саме коміти прийшли
git pull                      # тепер забираємо

# Клонувати чужий (або свій) репозиторій
git clone git@github.com:olena-koval/js-homework.git
cd js-homework
```

Якщо на remote є коміти, яких у вас немає, `push` буде відхилено:

```bash
git push
# ! [rejected]        main -> main (fetch first)
# error: failed to push some refs to 'github.com:olena-koval/js-homework.git'
# hint: Updates were rejected because the remote contains work that you do not
# hint: have locally. ...
```

Рішення: спочатку `git pull`, потім `git push`.

> 💡 Якщо `git pull` пише про «divergent branches», виконайте один раз `git config --global pull.rebase false` — тоді pull об'єднуватиме гілки через merge (детально про merge і rebase — в уроці 11).

### 7. README.md і Markdown

`README.md` — «обкладинка» репозиторію: GitHub автоматично показує його на головній сторінці. **Markdown** — проста розмітка тексту символами (цей урок теж написано в Markdown).

````markdown
# Назва проєкту

Короткий опис: що це і навіщо.

## Можливості

- Список задач з фільтрацією
- Збереження в **localStorage**
- Підтримка *темної* теми

## Як запустити

1. Клонуйте репозиторій
2. Відкрийте `index.html` у браузері

```bash
git clone git@github.com:olena-koval/todo-app.git
```

## Демо

[Відкрити сайт](https://olena-koval.github.io/todo-app/)

![Скриншот](./screenshot.png)

## Технології

| Технологія | Для чого |
|---|---|
| JavaScript | логіка |
| CSS | стилі |

- [x] Додавання задач
- [ ] Редагування задач
````

| Синтаксис | Результат |
|---|---|
| `#`, `##`, `###` | заголовки 1–3 рівня |
| `**текст**` / `*текст*` | **жирний** / *курсив* |
| `` `код` `` | `код` в рядку |
| ` ``` ` + назва мови | блок коду з підсвіткою |
| `- пункт` / `1. пункт` | маркований / нумерований список |
| `[текст](url)` | посилання |
| `![опис](шлях)` | зображення |
| `- [ ]` / `- [x]` | чекбокси |

> 💡 У VS Code відкрийте `.md`-файл і натисніть `Ctrl+Shift+V` (macOS: `Cmd+Shift+V`) — побачите прев'ю.

**Добрий README для навчального проєкту містить:** назву, опис, скриншот / демо-посилання, як запустити, використані технології, автора.

### 8. GitHub Pages — безкоштовний хостинг сторінки

**GitHub Pages** публікує HTML/CSS/JS-файли з репозиторію як сайт за адресою `https://<username>.github.io/<repo>/`. Ідеально для портфоліо.

Мінімальна структура:

```
my-first-page/
├── index.html      ← обов'язково саме index.html у корені
├── style.css
└── script.js
```

Кроки публікації:

1. Закомітьте та запуште файли в гілку `main`.
2. Репозиторій на GitHub → **Settings** → **Pages**.
3. **Source:** «Deploy from a branch»; **Branch:** `main`, папка `/ (root)` → **Save**.
4. Зачекайте 1–2 хвилини (прогрес — на вкладці **Actions**) і оновіть сторінку Settings → Pages: там з'явиться посилання «Your site is live at …».

> ⚠️ На GitHub Pages регістр букв у шляхах важливий: `Script.js` і `script.js` — різні файли. На Windows локально все працює, а на сайті — 404.

> ⚠️ Безкоштовний GitHub Pages працює для **публічних** репозиторіїв. Не публікуйте там секретні ключі — усе, що в репозиторії, бачать усі.

### 9. Правила здачі домашніх завдань (з цього уроку)

1. Кожне ДЗ — у репозиторії на GitHub (`js-homework` з папками `homework-NN` або окремий репозиторій, якщо так сказано в завданні).
2. Репозиторій **публічний**, містить `README.md` і `.gitignore`.
3. Історія з кількох осмислених комітів у форматі Conventional Commits (не один коміт «homework»).
4. Здаєте **посилання** на репозиторій (і на GitHub Pages, якщо є сторінка).
5. Після оцінювання викладач може залишити коментарі — виправлення додаєте новими комітами.

## 🛠 Практика в класі

### Завдання 1. SSH-доступ

Згенеруйте SSH-ключ, додайте його на GitHub і перевірте з'єднання.

Очікуваний результат:

```
Hi <ваш-username>! You've successfully authenticated, but GitHub does not provide shell access.
```

<details><summary>Рішення</summary>

```bash
ssh-keygen -t ed25519 -C "your.email@example.com"
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
cat ~/.ssh/id_ed25519.pub        # скопіювати → GitHub Settings → SSH and GPG keys → New SSH key
ssh -T git@github.com
```

Якщо бачите `Permission denied (publickey)` — ключ не додано на GitHub або не додано в ssh-agent; перевірте `ssh-add -l`.

</details>

### Завдання 2. Перший push

Завантажте локальний репозиторій `js-homework` (з уроку 09) на GitHub.

Очікуваний результат: на `github.com/<username>/js-homework` видно файли й усі коміти (вкладка «commits» показує ту саму історію, що й `git log --oneline`).

<details><summary>Рішення</summary>

```bash
cd js-homework
git status                  # має бути clean
git remote add origin git@github.com:<username>/js-homework.git
git remote -v
git push -u origin main
```

</details>

### Завдання 3. Зміна «з іншого комп'ютера»

1. На GitHub натисніть **Add file → Create new file**, створіть `README.md` з заголовком `# JS Homework` і описом. Закомітьте прямо на сайті (Commit changes) з повідомленням `docs: add readme`.
2. Локально виконайте `git fetch` і `git status` — що бачите?
3. Виконайте `git pull`, перевірте, що `README.md` з'явився локально.
4. Клонуйте репозиторій в **іншу** папку (`js-homework-copy`), змініть там README, закомітьте й запуште. Поверніться в оригінальну папку і заберіть зміни.

Очікуваний результат після кроку 2: `Your branch is behind 'origin/main' by 1 commit`.

<details><summary>Рішення</summary>

```bash
git fetch
git status          # Your branch is behind 'origin/main' by 1 commit, and can be fast-forwarded.
git pull
ls                  # README.md є

cd ..
git clone git@github.com:<username>/js-homework.git js-homework-copy
cd js-homework-copy
# редагуємо README.md
git add README.md
git commit -m "docs: describe repository structure"
git push

cd ../js-homework
git pull            # зміни з «іншого комп'ютера» отримано
```

</details>

### Завдання 4. Сторінка на GitHub Pages

Створіть новий репозиторій `top-movies` і опублікуйте сторінку, яка рендерить список фільмів з масиву (використовуємо `filter`, `toSorted`, `map` з уроку 07).

Стартовий код:

```html
<!-- index.html -->
<!DOCTYPE html>
<html lang="uk">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Мої топ-фільми</title>
  </head>
  <body>
    <h1>Мої топ-фільми</h1>
    <ul id="movies"></ul>
    <script src="script.js"></script>
  </body>
</html>
```

```js
// script.js
const movies = [
  { title: 'Тіні забутих предків', year: 1965, rating: 8.0 },
  { title: 'Інтерстеллар', year: 2014, rating: 8.7 },
  { title: 'Мавка. Лісова пісня', year: 2023, rating: 7.4 },
  { title: 'Початок', year: 2010, rating: 8.8 },
  { title: 'Слуга народу 2', year: 2016, rating: 6.1 },
];

// TODO: відібрати фільми з рейтингом >= 7, відсортувати за рейтингом (спадання),
// перетворити кожен на рядок "<li>Назва (рік) — ⭐ рейтинг</li>" і вставити в #movies
```

Очікуваний результат: сайт `https://<username>.github.io/top-movies/` показує 4 фільми, від «Початок» до «Мавка».

<details><summary>Рішення</summary>

```js
const list = document.querySelector('#movies');

list.innerHTML = movies
  .filter((m) => m.rating >= 7)
  .toSorted((a, b) => b.rating - a.rating)
  .map(({ title, year, rating }) => `<li>${title} (${year}) — ⭐ ${rating}</li>`)
  .join('');
```

```bash
mkdir top-movies && cd top-movies
git init
# створюємо index.html, script.js
git add .
git commit -m "feat: render top movies list"
# створюємо порожній репозиторій top-movies на GitHub
git remote add origin git@github.com:<username>/top-movies.git
git push -u origin main
# Settings → Pages → Deploy from a branch → main / (root) → Save
```

</details>

## ❌ Типові помилки початківців

| Помилка | Чому так стається | Як правильно |
|---|---|---|
| `Permission denied (publickey)` | Публічний ключ не додано на GitHub або ключ не в ssh-agent | Додайте `.pub` на GitHub, виконайте `ssh-add`, перевірте `ssh -T git@github.com` |
| Вводять пароль від GitHub при HTTPS — помилка | GitHub не приймає пароль акаунта для Git-операцій | Використовуйте SSH (або Personal Access Token) |
| `remote origin already exists` | `git remote add` виконали вдруге | `git remote -v`; змінити адресу: `git remote set-url origin <url>` |
| Створили репозиторій на GitHub з README, а потім `push` відхилено | На remote є коміт, якого немає локально | Створюйте порожній репозиторій або спочатку `git pull` |
| `push` відхилено: `fetch first` | Хтось (або ви з іншого місця) вже запушив зміни | `git pull`, потім `git push` |
| Клонували репозиторій всередину іншого репозиторію | Не подивились, у якій папці термінал | Перед `clone` перевіряйте `pwd`; клонуйте у звичайну папку |
| GitHub Pages показує 404 | Немає `index.html` у корені, не та гілка, або регістр у шляхах | Перевірте назву файлу, налаштування Pages, шляхи `src`/`href` |
| Закомітили `.env` з ключем у публічний репозиторій | Немає `.gitignore` | Негайно відкличте/змініть ключ; додайте `.env` у `.gitignore` |
| Завжди працюють прямо на сайті GitHub | Так простіше на старті | Редагуйте локально, комітьте, пуште — так працюють у командах |

## 🏠 Домашнє завдання (~4 год)

> Здача: посилання на репозиторії (і сторінку GitHub Pages) у формі здачі ДЗ.

### Завдання 1 (базовий). Репозиторій домашніх завдань на GitHub

1. Запуште `js-homework` з усіма попередніми ДЗ (07, 08, 09) на GitHub.
2. Додайте `README.md`: опис, структура папок (список з посиланнями на кожну папку), як запустити (`node homework-07/task1.js`), автор.
3. Переконайтесь, що в репозиторії немає `node_modules`, `.env`, системних файлів.

### Завдання 2 (середній). Сторінка-портфоліо на GitHub Pages

Створіть репозиторій `about-me` і опублікуйте сторінку через GitHub Pages:

- дані про себе зберігаються в JS-об'єкті (`name`, `city`, `bio`, `skills` — масив, `projects` — масив об'єктів `{ title, url, description }`);
- сторінка генерується з цих даних через `map` / `join` і деструктуризацію (див. Практику 4);
- у списку проєктів — щонайменше `js-homework` і `top-movies`;
- `README.md` з посиланням на живу сторінку і скриншотом;
- мінімум 5 комітів у форматі Conventional Commits.

### Завдання 3 (середній). Профільний README

Створіть спеціальний репозиторій з назвою, **що збігається з вашим username** (`<username>/<username>`), і додайте `README.md` — він з'явиться на головній сторінці вашого профілю. Вміст: привітання, чим займаєтесь / що вивчаєте, стек технологій (список або таблиця), посилання на сторінку з Завдання 2, контакти.

### Завдання 4 (⭐ просунутий). Два комп'ютери

1. Клонуйте `about-me` в іншу папку (імітація другого комп'ютера).
2. У «комп'ютері А» змініть `bio`, закомітьте, запуште.
3. У «комп'ютері Б», **не роблячи pull**, змініть інший файл (наприклад, CSS), закомітьте і спробуйте запушити. Що сталося?
4. Розв'яжіть ситуацію через `git pull` і `git push`.
5. Опишіть у `NOTES.md` (у репозиторії): що робили, які повідомлення показував Git, чим `fetch` відрізняється від `pull`. Додайте вивід `git log --oneline --graph`.

**Критерії оцінювання** (100 балів):

- [ ] Завдання 1: `js-homework` на GitHub, повна історія, README з описом та структурою, немає зайвих файлів — 25 балів
- [ ] Завдання 2: сторінка доступна за посиланням GitHub Pages, генерується з даних JS — 30 балів
- [ ] Завдання 3: профільний README відображається на сторінці профілю — 15 балів
- [ ] Завдання 4 (⭐): ситуація відтворена й розв'язана, пояснення в `NOTES.md` — 15 балів
- [ ] Якість комітів (Conventional Commits, атомарність) і Markdown-оформлення — 15 балів

## ❓ Питання для самоперевірки

1. Що таке remote і що означає `origin`?
2. Чим SSH-авторизація відрізняється від HTTPS? Який ключ можна показувати іншим?
3. Навіщо прапорець `-u` у `git push -u origin main`?
4. Чим `git fetch` відрізняється від `git pull`?
5. Коли використовують `git clone`, а коли `git pull`?
6. Чому `git push` може бути відхилено і як це виправити?
7. Які розділи має містити хороший README навчального проєкту?
8. Як зробити посилання і блок коду в Markdown?
9. Які умови мають виконуватися, щоб сайт відкрився на GitHub Pages?

<details><summary>Відповіді (для викладача)</summary>

1. Remote — віддалена копія репозиторію (на GitHub). `origin` — стандартне коротке ім'я основного remote замість повної URL-адреси.
2. HTTPS вимагає логін + токен; SSH використовує пару ключів, налаштовану один раз. Показувати можна лише публічний ключ (`.pub`).
3. Зв'язує локальну гілку з віддаленою (upstream), щоб далі писати просто `git push` / `git pull`.
4. `fetch` лише завантажує нові коміти з remote, не змінюючи робочі файли й поточну гілку; `pull` = `fetch` + злиття змін у поточну гілку.
5. `clone` — один раз, щоб отримати репозиторій, якого локально ще немає; `pull` — регулярно, щоб оновити вже наявний.
6. На remote є коміти, яких немає локально. Спочатку `git pull` (за потреби розв'язати конфлікти), потім `git push`.
7. Назва, опис, демо/скриншот, як запустити, технології, автор (за бажанням — структура, плани).
8. Посилання: `[текст](https://...)`; блок коду: три зворотні лапки з назвою мови, код, три зворотні лапки.
9. Публічний репозиторій, увімкнено Pages (гілка `main`, root), `index.html` у корені, правильні (з урахуванням регістру) відносні шляхи до файлів; зачекати завершення деплою.

</details>

## 📚 Корисні ресурси

- [GitHub Docs — Generating a new SSH key and adding it to the ssh-agent](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
- [GitHub Docs — Adding a new SSH key to your GitHub account](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)
- [GitHub Docs — Basic writing and formatting syntax (Markdown)](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
- [GitHub Docs — Creating a GitHub Pages site](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site)
- [GitHub Docs — Managing your profile README](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-github-profile/customizing-your-profile/managing-your-profile-readme)
- [Pro Git (укр.) — розділ «Робота з віддаленими сховищами»](https://git-scm.com/book/uk/v2)
- [git-scm.com — git push](https://git-scm.com/docs/git-push) · [git pull](https://git-scm.com/docs/git-pull) · [git fetch](https://git-scm.com/docs/git-fetch)

**Наступний урок:** [11-branching-strategy.md](11-branching-strategy.md) — Гілки, конфлікти, Branching strategy
