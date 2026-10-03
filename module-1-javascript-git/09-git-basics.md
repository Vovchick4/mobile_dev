# Урок 09. Git: основи версіонування

> **Модуль 1. Фундамент JavaScript та Git** · Аудиторно: 2 год · Самостійно: 4 год

## 🎯 Мета уроку

Зрозуміти, навіщо розробникам система контролю версій, налаштувати Git і навчитися щоденному циклу роботи: змінити файли → переглянути зміни → зберегти «знімок» (commit) з якісним повідомленням.

**Після уроку студент зможе:**

- пояснити, що таке система контролю версій (VCS) і чим Git відрізняється від GitHub;
- встановити та налаштувати Git (`user.name`, `user.email`, гілка `main`);
- створити репозиторій і робити коміти: `git init`, `git status`, `git add`, `git commit`;
- переглядати історію та зміни: `git log`, `git diff`;
- скасовувати незбережені зміни через `git restore` і виключати файли через `.gitignore`;
- писати зрозумілі повідомлення комітів у форматі Conventional Commits.

## 📋 Передумови

- Уроки 01–08: є папки з домашніми завданнями (`homework-07`, `homework-08`) — ми покладемо їх під Git.
- Вміння відкривати термінал (у VS Code: **Terminal → New Terminal**) і переходити між папками (`cd`, `ls` / `dir`).
- Права на встановлення програм на комп'ютері.

## ⏱ План заняття (для викладача)

| Час | Етап | Що робимо |
|---|---|---|
| 0:00–0:10 | Мотивація | Історія «диплом_фінал_точно_фінал2.docx», навіщо VCS, Git vs GitHub |
| 0:10–0:25 | Налаштування | Встановлення, `git --version`, `git config` — усі разом, викладач перевіряє |
| 0:25–0:45 | Теорія + демо | Три зони Git, `init`, `status`, `add`, `commit` |
| 0:45–1:00 | Практика 1 | Перший репозиторій і перші коміти |
| 1:00–1:20 | Теорія + демо | `log`, `diff`, `restore`, `.gitignore` |
| 1:20–1:35 | Теорія | Хороші повідомлення комітів, Conventional Commits |
| 1:35–1:55 | Практика 2–3 | «Машина часу»: diff, restore; `.gitignore` для JS-проєкту |
| 1:55–2:00 | Підсумки | Шпаргалка команд, пояснення домашнього завдання |

## 📖 Теорія

### 1. Навіщо потрібна система контролю версій

Знайома ситуація?

```
диплом.docx
диплом_новий.docx
диплом_фінал.docx
диплом_фінал_точно_фінал2.docx
диплом_фінал_ВИПРАВЛЕНО_ОСТАННІЙ.docx
```

**Система контролю версій** (VCS, Version Control System) вирішує цю проблему по-дорослому. Уявіть **збереження в комп'ютерній грі**: перед складним рівнем ви робите сейв, і якщо щось пішло не так — повертаєтесь до нього. Git робить такі «сейви» для коду, і до того ж:

- зберігає **повну історію**: хто, що, коли і **навіщо** змінив;
- дозволяє **повернутися** до будь-якої попередньої версії;
- дає змогу **кільком людям** працювати над одним проєктом одночасно;
- дозволяє безпечно **експериментувати** в окремих гілках (урок 11).

| | Git | GitHub |
|---|---|---|
| Що це | Програма на вашому комп'ютері | Вебсервіс (сайт) |
| Для чого | Зберігає історію змін локально | Зберігає репозиторії в інтернеті, командна робота |
| Чи потрібен інтернет | Ні | Так |
| Аналогія | Фотоапарат, що робить знімки | Хмарний фотоальбом |

GitHub ми підключимо на [уроці 10](10-github-remote.md). Сьогодні — лише Git, лише локально.

### 2. Встановлення

- **Windows:** завантажте інсталятор з [git-scm.com](https://git-scm.com/downloads). У майстрі встановлення можна залишати налаштування за замовчуванням; разом з Git встановиться термінал **Git Bash**.
- **macOS:** виконайте в терміналі `xcode-select --install` або (якщо є Homebrew) `brew install git`.
- **Linux (Ubuntu/Debian):** `sudo apt update && sudo apt install git`.

Перевірка:

```bash
git --version
# git version 2.51.0  (номер версії може бути іншим — головне, щоб команда спрацювала)
```

### 3. Перше налаштування

Git підписує кожен коміт вашим ім'ям та email. Налаштовуємо **один раз** на комп'ютері:

```bash
git config --global user.name "Olena Koval"
git config --global user.email "olena.koval@example.com"

# Основна гілка нових репозиторіїв називатиметься main (сучасний стандарт)
git config --global init.defaultBranch main

# VS Code як редактор для повідомлень комітів (необов'язково)
git config --global core.editor "code --wait"

# Перевірити налаштування
git config --list --global
# user.name=Olena Koval
# user.email=olena.koval@example.com
# init.defaultbranch=main
# core.editor=code --wait
```

> 💡 Використовуйте той самий email, з яким зареєструєтесь на GitHub (урок 10) — тоді коміти будуть прив'язані до вашого профілю.

### 4. Три зони Git

Найважливіша ідея уроку. Уявіть фотостудію:

1. **Working directory** (робоча папка) — сцена, де ви розставляєте предмети (редагуєте файли).
2. **Staging area** (індекс, «зона підготовки») — кадр у видошукачі: ви обираєте, що саме потрапить на фото.
3. **Repository** (репозиторій, папка `.git`) — фотоальбом, куди назавжди вклеюються знімки (коміти).

```
 Working directory        Staging area            Repository (.git)
 (редагуємо файли)  ──►  (готуємо знімок)  ──►   (історія комітів)
                 git add               git commit
```

**Commit** (коміт) — це знімок стану всіх відстежуваних файлів у певний момент + повідомлення, автор і дата. У кожного коміту є унікальний ідентифікатор — **хеш** (наприклад, `a1b2c3d`).

Стани файлу:

| Стан | Що означає |
|---|---|
| **untracked** | Новий файл, Git його ще не відстежує |
| **modified** | Відстежуваний файл змінено, але зміни не в staging |
| **staged** | Зміни додано в staging, вони потраплять у наступний коміт |
| **committed** | Зміни збережено в історії |

### 5. `git init` — створюємо репозиторій

```bash
mkdir js-homework
cd js-homework
git init
# Initialized empty Git repository in /home/olena/js-homework/.git/
```

Git створив приховану папку `.git` — там живе вся історія. Видалите її — зникне історія (файли проєкту залишаться).

> ⚠️ Не виконуйте `git init` у домашній папці користувача чи на робочому столі — тоді Git почне стежити за всіма вашими файлами. Один проєкт = одна папка = один репозиторій.

### 6. `git status` — «що відбувається?»

Найчастіша команда Git. Запускайте її постійно — вона нічого не ламає.

```bash
echo "console.log('Hello, Git!');" > app.js
git status
# On branch main
#
# No commits yet
#
# Untracked files:
#   (use "git add <file>..." to include in what will be committed)
#         app.js
#
# nothing added to commit but untracked files present (use "git add" to track)
```

Зверніть увагу: Git сам підказує наступну команду.

### 7. `git add` і `git commit`

```bash
git add app.js          # додати конкретний файл у staging
git status
# Changes to be committed:
#   (use "git rm --cached <file>..." to unstage)
#         new file:   app.js

git commit -m "feat: add hello world script"
# [main (root-commit) 3f2a1bc] feat: add hello world script
#  1 file changed, 1 insertion(+)
#  create mode 100644 app.js
```

Варіанти `git add`:

| Команда | Що додає |
|---|---|
| `git add app.js` | один файл |
| `git add src/` | усю папку |
| `git add .` | усі зміни в поточній папці (і вкладених) |

> 💡 `git commit` без `-m` відкриє редактор для довшого повідомлення: перший рядок — заголовок, порожній рядок, далі опис.

> ⚠️ Перед `git add .` завжди дивіться `git status` — щоб випадково не закомітити зайве (паролі, великі файли).

### 8. `git log` — історія

```bash
git log
# commit 7d9e4f2a8c... (HEAD -> main)
# Author: Olena Koval <olena.koval@example.com>
# Date:   Sat Oct 3 14:20:11 2026 +0300
#
#     feat: add greeting function
#
# commit 3f2a1bc6e1...
# Author: Olena Koval <olena.koval@example.com>
# Date:   Sat Oct 3 14:05:42 2026 +0300
#
#     feat: add hello world script

git log --oneline        # коротко: один коміт — один рядок
# 7d9e4f2 (HEAD -> main) feat: add greeting function
# 3f2a1bc feat: add hello world script

git log --oneline -5     # лише останні 5
git show 3f2a1bc         # подробиці конкретного коміту з усіма змінами
```

`HEAD` — це вказівник «ви зараз тут» (на останній коміт поточної гілки).

> 💡 Якщо `git log` показує двокрапку `:` внизу екрана — це режим перегляду. Гортайте стрілками, вихід — клавіша `q`.

### 9. `git diff` — що саме змінилося

Змінимо файл:

```js
// app.js
function greet(name) {
  return `Привіт, ${name}!`;
}

console.log(greet('Олена'));
```

```bash
git diff                 # зміни, які ще НЕ в staging
# diff --git a/app.js b/app.js
# --- a/app.js
# +++ b/app.js
# @@ -1,3 +1,5 @@
#  function greet(name) {
# -  return 'Hello, ' + name;
# +  return `Привіт, ${name}!`;
#  }
# +
# +console.log(greet('Олена'));

git add app.js
git diff                 # тепер порожньо!
git diff --staged        # зміни, які вже в staging (потраплять у коміт)
```

Рядки з `-` (червоні) — видалені, з `+` (зелені) — додані.

> 💡 У VS Code вкладка **Source Control** (`Ctrl+Shift+G`) показує те саме візуально: клік на файл відкриває порівняння «до / після». Але спочатку навчіться командам — вони працюють будь-де.

### 10. `git restore` — скасувати зміни

| Ситуація | Команда | Що робить |
|---|---|---|
| Зіпсував файл, хочу повернути як в останньому коміті | `git restore app.js` | Відкидає **незбережені** зміни у файлі |
| Додав файл у staging помилково | `git restore --staged app.js` | Прибирає зі staging, зміни у файлі **залишаються** |
| Хочу файл у стані з певного коміту | `git restore --source=3f2a1bc app.js` | Відновлює версію файлу з того коміту |

```bash
# Випадково стерли половину файлу...
git status
#         modified:   app.js
git restore app.js
git status
# nothing to commit, working tree clean   ✅ файл як у останньому коміті
```

> ⚠️ `git restore <file>` **безповоротно** видаляє незакомічені зміни у файлі — їх не було в історії, тож Git не може їх повернути. Саме тому комітьте часто.

> 💡 У старих туторіалах замість `git restore` пишуть `git checkout -- file` або `git reset HEAD file`. Це старі команди; сучасні `git restore` і `git switch` (урок 11) зрозуміліші.

### 11. `.gitignore` — що Git має ігнорувати

Не все має потрапляти в репозиторій:

- `node_modules/` — встановлені бібліотеки (сотні мегабайт; відновлюються командою `npm install`);
- `.env` — **паролі, API-ключі** (ніколи не комітимо!);
- `dist/`, `build/` — зібрані файли (генеруються автоматично);
- системне сміття: `.DS_Store` (macOS), `Thumbs.db` (Windows), логи.

Створіть у корені репозиторію файл `.gitignore`:

```gitignore
# Залежності
node_modules/

# Секрети
.env
.env.local

# Результати збірки
dist/
build/

# Логи
*.log

# Системні файли
.DS_Store
Thumbs.db

# Налаштування редактора (крім спільних)
.vscode/*
!.vscode/extensions.json
```

Синтаксис: `#` — коментар, `*` — будь-які символи, `/` в кінці — папка, `!` — виняток.

```bash
git status   # node_modules і .env більше не з'являються у списку
git add .gitignore
git commit -m "chore: add gitignore"
```

> ⚠️ `.gitignore` не діє на файли, які **вже** закомічені. Якщо `.env` уже в історії — прибрати з відстеження: `git rm --cached .env`, закомітити, а сам ключ — **змінити** (вважайте його скомпрометованим).

### 12. Хороші повідомлення комітів

Повідомлення коміту — лист собі та колегам у майбутнє. Через пів року «fix» нічого не скаже.

| ❌ Погано | ✅ Добре |
|---|---|
| `fix` | `fix: prevent negative quantity in cart` |
| `changes` | `feat: add filter by category to product list` |
| `asdfgh` | `docs: describe how to run the project` |
| `зробив все` | `refactor: extract price formatting into function` |
| `fixed bug and added button and changed colors` | три окремі коміти |

Правила:

1. **Один коміт — одна логічна зміна** (атомарні коміти).
2. Заголовок — коротко (до ~50–72 символів), **наказовий спосіб**: «add», «fix», а не «added», «fixes» (читається як «цей коміт: add …»).
3. Без крапки в кінці заголовка.
4. Якщо потрібно пояснити «чому» — після порожнього рядка напишіть тіло повідомлення.
5. Мова — та, що прийнята в команді. У більшості компаній — англійська; у цьому курсі пишемо англійською.

### 13. Conventional Commits

**Conventional Commits** — популярна угода про формат повідомлень. Її використовують багато компаній і open-source проєктів, а інструменти вміють з неї автоматично генерувати changelog.

```
<тип>(<область, необов'язково>): <короткий опис>

[необов'язкове тіло]

[необов'язковий футер]
```

| Тип | Коли |
|---|---|
| `feat` | нова функціональність |
| `fix` | виправлення бага |
| `docs` | лише документація (README, коментарі) |
| `style` | форматування, пробіли, крапки з комою (без зміни логіки) |
| `refactor` | переписування коду без зміни поведінки |
| `test` | додавання / зміна тестів |
| `chore` | службові задачі: конфіги, залежності, `.gitignore` |

Приклади:

```bash
git commit -m "feat(cart): add remove item button"
git commit -m "fix(weather): show error when city not found"
git commit -m "docs: add setup instructions to readme"
git commit -m "refactor(todos): use filter instead of for loop"
git commit -m "feat(api)!: change response format of /users"   # ! — breaking change
```

### 14. Шпаргалка щоденного циклу

```bash
git status                     # 1. Що змінилось?
git diff                       # 2. Що саме змінилось?
git add <файли>                # 3. Готуємо знімок
git diff --staged              # 4. Перевіряємо, що увійде в коміт
git commit -m "type: message"  # 5. Зберігаємо
git log --oneline              # 6. Дивимось історію
```

## 🛠 Практика в класі

### Завдання 1. Перший репозиторій

1. Створіть папку `git-practice`, ініціалізуйте в ній репозиторій.
2. Створіть файл `shopping-list.js`:

```js
// Список покупок
const items = ['хліб', 'молоко'];
console.log(items);
```

3. Перевірте `git status`, додайте файл, зробіть коміт `feat: add shopping list`.
4. Додайте `'сир'` у масив, закомітьте як `feat: add cheese to shopping list`.
5. Виведіть історію коротко.

Очікуваний результат `git log --oneline` (хеші будуть інші):

```
b4c5d6e (HEAD -> main) feat: add cheese to shopping list
a1b2c3d feat: add shopping list
```

<details><summary>Рішення</summary>

```bash
mkdir git-practice
cd git-practice
git init
# створюємо shopping-list.js у VS Code
git status
git add shopping-list.js
git commit -m "feat: add shopping list"
# редагуємо: const items = ['хліб', 'молоко', 'сир'];
git status
git diff
git add shopping-list.js
git commit -m "feat: add cheese to shopping list"
git log --oneline
```

</details>

### Завдання 2. Машина часу

1. Видаліть з `shopping-list.js` усі рядки і збережіть файл (імітуємо «зламаний» файл).
2. Подивіться `git status` і `git diff`.
3. Поверніть файл через `git restore`.
4. Додайте функцію `addItem`, додайте файл у staging, а потім **передумайте** і приберіть його зі staging (зміни у файлі мають залишитись).
5. Нарешті закомітьте зміну з правильним повідомленням.

Очікуваний результат: після кроку 3 — `nothing to commit, working tree clean`; після кроку 4 файл у стані `modified` (не staged).

<details><summary>Рішення</summary>

```bash
git status          # modified: shopping-list.js
git diff            # усі рядки з "-"
git restore shopping-list.js
git status          # working tree clean

# додали функцію addItem у файл
git add shopping-list.js
git restore --staged shopping-list.js
git status          # Changes not staged for commit: modified: shopping-list.js

git add shopping-list.js
git commit -m "feat: add addItem function"
```

</details>

### Завдання 3. `.gitignore` для JS-проєкту

1. Створіть у `git-practice` файли `.env` (з рядком `API_KEY=secret123`), `debug.log` і папку `node_modules` з будь-яким файлом всередині.
2. Подивіться `git status` — вони всі видно як untracked.
3. Створіть `.gitignore`, щоб ці файли зникли зі статусу.
4. Закомітьте `.gitignore`.

Очікуваний результат: `git status` показує лише `.gitignore`, після коміту — `working tree clean`.

<details><summary>Рішення</summary>

```bash
echo "API_KEY=secret123" > .env
echo "some log" > debug.log
mkdir node_modules
echo "lib" > node_modules/lib.js
git status            # .env, debug.log, node_modules/ — untracked

# .gitignore:
# node_modules/
# .env
# *.log

git status            # Untracked files: .gitignore
git add .gitignore
git commit -m "chore: add gitignore"
git status            # nothing to commit, working tree clean
```

</details>

## ❌ Типові помилки початківців

| Помилка | Чому так стається | Як правильно |
|---|---|---|
| `fatal: not a git repository` | Команду запущено не в папці репозиторію | `cd` у папку проєкту або `git init` |
| `git init` у домашній папці / на робочому столі | Git почав стежити за всім підряд | Видаліть зайву `.git` і ініціалізуйте лише в папці проєкту |
| Коміт підписано не тим ім'ям / email | Не налаштовано `git config` | Налаштуйте `user.name` / `user.email` перед першим комітом |
| Змінили файл, зробили `git commit`, а зміни не потрапили | Забули `git add` | `git status` → `git add` → `git commit` |
| Застрягли у Vim після `git commit` без `-m` | Відкрився редактор за замовчуванням | `Esc`, потім `:wq` + Enter; надалі `-m` або `core.editor "code --wait"` |
| Закомітили `node_modules` або `.env` | Не було `.gitignore`, використали `git add .` наосліп | Створюйте `.gitignore` першим комітом; дивіться `git status` перед `add` |
| Один гігантський коміт «все за тиждень» | Комітили рідко | Комітьте кожну завершену логічну зміну |
| `git restore` знищив потрібні зміни | Команда безповоротно відкидає незакомічене | Комітьте частіше; перед `restore` перевіряйте `git diff` |

## 🏠 Домашнє завдання (~4 год)

Усе домашнє завдання — локально (на GitHub завантажимо на наступному уроці, тож **не видаляйте** репозиторій!).

### Завдання 1 (базовий). Репозиторій домашніх завдань

1. Створіть папку `js-homework`, ініціалізуйте репозиторій.
2. Першим комітом додайте `.gitignore` (мінімум: `node_modules/`, `.env`, `*.log`, `.DS_Store`).
3. Скопіюйте туди папки `homework-07` та `homework-08` і закомітьте **кожне завдання окремим комітом** (наприклад, `feat(hw07): add weather statistics`).
4. Мінімум 8 комітів, усі — у форматі Conventional Commits.

### Завдання 2 (базовий). Журнал команд

Створіть у репозиторії файл `git-log.txt` і збережіть у нього результат команди:

```bash
git log --oneline > git-log.txt
```

Закомітьте цей файл (`docs: add git log snapshot`).

### Завдання 3 (середній). Робота з diff і restore

1. Внесіть у будь-яке завдання 3 різні зміни у 2 різних файлах.
2. Через `git add <file>` закомітьте лише зміни **одного** файлу.
3. Зміни в іншому файлі скасуйте через `git restore`.
4. Створіть файл `notes.md` і опишіть (своїми словами, 5–10 речень), що ви робили на кожному кроці та що показували `git status` і `git diff`. Закомітьте.

### Завдання 4 (⭐ просунутий). Досліджуємо Git глибше

Самостійно розберіться з командами і додайте до `notes.md` короткі пояснення з прикладами:

- `git commit --amend` — виправлення останнього коміту (і чому його не можна робити з уже опублікованими комітами);
- `git log --oneline --graph --all`;
- `git log -p -- <file>` — історія змін конкретного файлу;
- `git show HEAD~1` — що означає `HEAD~1`.

**Критерії оцінювання** (100 балів):

- [ ] Репозиторій створено, `.gitignore` — перший коміт, у репозиторії немає зайвих файлів — 20 балів
- [ ] Мінімум 8 атомарних комітів (одна логічна зміна = один коміт) — 20 балів
- [ ] Усі повідомлення у форматі Conventional Commits, наказовий спосіб, без «fix», «asdf» — 20 балів
- [ ] Завдання 2 виконано — 10 балів
- [ ] Завдання 3: часткове додавання і restore виконані, `notes.md` пояснює кроки — 20 балів
- [ ] Завдання 4 (⭐) — 10 балів

## ❓ Питання для самоперевірки

1. Яку проблему вирішує система контролю версій? Наведіть 3 переваги.
2. Чим Git відрізняється від GitHub?
3. Назвіть три зони Git і команди, які переносять зміни між ними.
4. Що таке коміт і що він містить?
5. Яка різниця між `git diff` і `git diff --staged`?
6. Чим `git restore file` відрізняється від `git restore --staged file`?
7. Що варто додати в `.gitignore` JS-проєкту? Чому `.env` ніколи не комітять?
8. Перепишіть повідомлення «fixed the bug with login» у форматі Conventional Commits.
9. Що буде, якщо видалити папку `.git`?

<details><summary>Відповіді (для викладача)</summary>

1. Хаос з версіями файлів і неможливість безпечно повернутись. Переваги: історія змін з авторами та причинами; повернення до будь-якої версії; паралельна командна робота; безпечні експерименти в гілках.
2. Git — локальна програма для версіонування; GitHub — онлайн-сервіс для зберігання Git-репозиторіїв та командної роботи.
3. Working directory → (`git add`) → staging area → (`git commit`) → repository. Назад: `git restore --staged`, `git restore`.
4. Знімок стану відстежуваних файлів + автор, дата, повідомлення, посилання на батьківський коміт; ідентифікується хешем.
5. `git diff` — зміни у робочій папці, ще не додані в staging; `git diff --staged` — зміни, що вже в staging і увійдуть у коміт.
6. Перша відкидає незакомічені зміни у файлі (безповоротно); друга лише прибирає файл зі staging, зміни у файлі залишаються.
7. `node_modules/`, `.env`, `dist/`/`build/`, `*.log`, `.DS_Store`. `.env` містить секрети (ключі, паролі), які після потрапляння в історію/на GitHub вважаються скомпрометованими.
8. Напр. `fix(auth): handle wrong password on login`.
9. Зникне вся історія Git; файли проєкту залишаться, але це буде звичайна папка, не репозиторій.

</details>

## 📚 Корисні ресурси

- [Pro Git — книга українською](https://git-scm.com/book/uk/v2)
- [git-scm.com — Документація](https://git-scm.com/docs)
- [git-scm.com — git restore](https://git-scm.com/docs/git-restore)
- [git-scm.com — gitignore](https://git-scm.com/docs/gitignore)
- [GitHub — колекція шаблонів .gitignore](https://github.com/github/gitignore)
- [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/)
- [GitHub Docs — Set up Git](https://docs.github.com/en/get-started/git-basics/set-up-git)

**Наступний урок:** [10-github-remote.md](10-github-remote.md) — GitHub: віддалені репозиторії
