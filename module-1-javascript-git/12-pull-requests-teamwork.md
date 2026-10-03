# Урок 12. Pull Requests та командна розробка

> **Модуль 1. Фундамент JavaScript та Git** · Аудиторно: 2 год · Самостійно: 4 год

## 🎯 Мета уроку

Навчитися працювати з кодом у команді так, як це роблять у реальних компаніях: пропонувати зміни через Pull Request, проводити code review та організовувати роботу через Issues і GitHub Projects.

**Після уроку студент зможе:**

- пояснити різницю між роботою через **fork** і через **спільний репозиторій** та обрати потрібний підхід;
- створити Pull Request з гілки, оформивши зрозумілу назву та опис за шаблоном;
- провести code review: залишити коментарі до рядків, запропонувати зміну (suggestion), схвалити або запросити зміни;
- конструктивно давати й отримувати фідбек, виправляти код за коментарями рев'ю;
- налаштувати branch protection для гілки `main`;
- створити Issue, додати його на дошку GitHub Projects та автоматично закрити його через PR (`Closes #12`).

## 📋 Передумови

- Урок 09: `git add`, `git commit`, `git log`, `.gitignore`.
- Урок 10: `git clone`, `git push`, `git pull`, віддалений репозиторій `origin`.
- Урок 11: створення гілок (`git switch -c`), злиття, розв'язання конфліктів, GitHub Flow.
- Акаунт на GitHub, налаштований Git (ім'я, email, автентифікація).

## ⏱ План заняття (для викладача)

| Час | Етап | Що робимо |
|---|---|---|
| 0:00–0:10 | Розминка | Згадуємо GitHub Flow з уроку 11: гілка → коміти → push → ? (відповідь: PR) |
| 0:10–0:30 | Теорія | Що таке Pull Request, fork vs спільний репозиторій, анатомія PR |
| 0:30–0:50 | Теорія + демо | Створення PR наживо, шаблон опису, code review, suggestions, Request changes |
| 0:50–1:00 | Теорія | Етикет code review: як давати й отримувати фідбек |
| 1:00–1:15 | Теорія + демо | Branch protection, Issues, GitHub Projects, `Closes #N` |
| 1:15–1:50 | Практика в парах | Завдання 1–3: спільний репозиторій, Issues, PR, взаємне рев'ю, виправлення |
| 1:50–2:00 | Підсумок | Розбір типових помилок, пояснення домашнього завдання |

## 📖 Теорія

### Навіщо потрібен Pull Request

Уявіть, що ви пишете спільну курсову з друзями в одному документі. Якщо кожен буде одразу редагувати фінальний текст, швидко вийде хаос. Значно краще: кожен пише свою частину в чернетці, а потім каже: «Подивіться, будь ласка, і якщо все ок — вставимо у фінальну версію».

**Pull Request (PR)** — саме така пропозиція: «Ось мої зміни з гілки `feature/login`. Перегляньте їх і, будь ласка, влийте (merge) у `main`». У GitLab те саме називається **Merge Request (MR)**.

PR — це не команда Git, а функція платформи (GitHub, GitLab, Bitbucket). Git лише зберігає гілки, а GitHub дає зручне місце, щоб:

- побачити **diff** — різницю між гілками (що додано зеленим, що видалено червоним);
- обговорити зміни, залишаючи коментарі прямо до рядків коду;
- автоматично запустити перевірки (тести, лінтер) — про це у Модулі 2;
- зберегти історію рішень: через рік можна відкрити PR і зрозуміти, *чому* код став саме таким.

> 💡 У компаніях майже ніколи не пушать напряму в `main`. Будь-яка зміна — навіть виправлення однієї літери — йде через PR і рев'ю хоча б однієї людини.

### Повний цикл GitHub Flow з PR

```bash
# 1. Оновлюємо main
git switch main
git pull

# 2. Створюємо гілку під задачу
git switch -c feature/add-cart-counter

# 3. Працюємо і комітимо невеликими кроками
git add .
git commit -m "feat: add cart counter to header"

# 4. Відправляємо гілку на GitHub (перший раз з -u)
git push -u origin feature/add-cart-counter
# У відповіді Git покаже посилання:
# remote: Create a pull request for 'feature/add-cart-counter' on GitHub by visiting:
# remote:   https://github.com/<user>/<repo>/pull/new/feature/add-cart-counter

# 5. Відкриваємо PR на GitHub → рев'ю → виправлення → merge
# 6. Після merge: оновлюємо main і видаляємо локальну гілку
git switch main
git pull
git branch -d feature/add-cart-counter
```

Якщо після рев'ю потрібно щось виправити — **не створюйте новий PR**. Просто зробіть нові коміти в ту саму гілку і запуште їх: PR оновиться автоматично.

```bash
# виправили код за коментарями
git add .
git commit -m "fix: handle empty cart in counter"
git push   # PR на GitHub оновився сам
```

### Fork чи спільний репозиторій?

Є дві моделі командної роботи.

| | Спільний репозиторій (shared repo) | Fork |
|---|---|---|
| Що це | Усі учасники — collaborators одного репозиторію і пушать свої гілки в нього | Кожен робить власну копію репозиторію у своєму акаунті й пушить туди |
| Права | Потрібен доступ на запис (Settings → Collaborators) | Доступ на запис не потрібен |
| PR | З гілки `feature/x` у `main` того самого репо | З `your-name/repo:feature/x` в `original/repo:main` |
| Де використовують | Команди в компанії, навчальні командні проєкти | Open source, зовнішні контрибутори, тестові завдання |

**Аналогія:** спільний репозиторій — це спільна кухня в офісі, куди в усіх є ключ. Fork — ви взяли рецепт додому, приготували у себе й приносите страву на дегустацію.

Робота через fork:

```bash
# 1. На GitHub натискаємо кнопку Fork → з'являється копія your-name/repo
# 2. Клонуємо СВІЙ fork
git clone https://github.com/your-name/weather-app.git
cd weather-app

# 3. Додаємо оригінальний репозиторій як другий remote з назвою upstream
git remote add upstream https://github.com/original-owner/weather-app.git
git remote -v
# origin    https://github.com/your-name/weather-app.git (fetch)
# origin    https://github.com/your-name/weather-app.git (push)
# upstream  https://github.com/original-owner/weather-app.git (fetch)
# upstream  https://github.com/original-owner/weather-app.git (push)

# 4. Щоб отримати свіжі зміни з оригіналу
git switch main
git pull upstream main
git push origin main

# 5. Далі як завжди: гілка → коміти → push в origin → PR в оригінальний репо
```

> 💡 На GitHub у вашому fork є кнопка **Sync fork** — вона робить те саме, що крок 4, у браузері.

У цьому курсі для командних проєктів використовуємо **спільний репозиторій**, а fork — для домашніх завдань, де викладач дає шаблон.

### Анатомія Pull Request на GitHub

Коли ви натискаєте **Compare & pull request**, з'являється форма:

- **base** ← **compare**: у яку гілку вливаємо (`main`) і яку гілку пропонуємо (`feature/...`);
- **Title** — коротка назва;
- **Description** — опис (підтримує Markdown);
- праворуч: **Reviewers** (хто має переглянути), **Assignees** (хто відповідає), **Labels** (мітки: `bug`, `enhancement`), **Projects**, **Development** (пов'язані Issues).

Кнопка **Create pull request** має стрілочку з варіантом **Create draft pull request**. **Draft PR** означає «ще в роботі, але можна подивитися» — його не можна випадково змерджити.

Вкладки відкритого PR:

| Вкладка | Що там |
|---|---|
| Conversation | Опис, загальні коментарі, статус рев'ю, кнопка Merge |
| Commits | Список комітів гілки |
| Checks | Автоматичні перевірки (CI) |
| Files changed | Diff: тут проводять рев'ю й коментують рядки |

### Як написати хорошу назву та опис PR

Назва має відповідати на питання «що робить цей PR?». Зручно використовувати ті ж префікси, що й у комітах (Conventional Commits):

```
✅ feat: add search by city name
✅ fix: show error when city is not found
✅ refactor: extract renderWeather into separate function
❌ changes
❌ fix
❌ Оновив файли
```

Опис — це лист рев'юеру. Він не знає, що ви робили останні 3 години. Щоб нічого не забувати, команди створюють **шаблон PR**: файл `.github/pull_request_template.md` у репозиторії. GitHub автоматично підставляє його в поле опису кожного нового PR.

```markdown
## Що зроблено
<!-- Коротко: яку задачу вирішує цей PR -->

## Пов'язана задача
Closes #

## Як перевірити
1. Відкрити `index.html` у браузері
2. ...

## Скріншоти (якщо змінювався інтерфейс)

## Чекліст
- [ ] Код запускається без помилок у консолі
- [ ] Я перечитав(-ла) свій diff перед тим, як просити рев'ю
- [ ] Видалено зайві `console.log` і закоментований код
- [ ] Назви змінних і функцій зрозумілі
```

Приклад заповненого опису:

```markdown
## Що зроблено
Додано пошук погоди за назвою міста. Якщо місто не знайдено — показуємо повідомлення
замість порожнього екрана.

## Пов'язана задача
Closes #7

## Як перевірити
1. Відкрити `index.html`
2. Ввести "Kyiv" → натиснути "Пошук" → бачимо температуру
3. Ввести "Qwerty123" → бачимо "Місто не знайдено"

## Скріншоти
![search](https://user-images...png)

## Чекліст
- [x] Код запускається без помилок у консолі
- [x] Я перечитав свій diff
- [x] Видалено зайві console.log
- [x] Назви змінних зрозумілі
```

> 💡 **Маленькі PR — щасливі рев'юери.** PR на 50–200 рядків переглядають за 10 хвилин і уважно. PR на 2000 рядків — «LGTM» не дивлячись. Одна задача = один PR.

> ⚠️ **Перед тим як просити рев'ю, перегляньте свій diff самі** на вкладці Files changed. Так ви знайдете половину проблем (забутий `console.log`, випадково доданий файл) ще до того, як їх побачить колега.

### Code review: як це виглядає

**Code review** — це перегляд коду колегою перед злиттям. Мета — не «знайти винного», а:

1. знайти помилки, поки вони дешеві;
2. зробити код зрозумілим для всієї команди;
3. ділитися знаннями (джуніори вчаться на рев'ю найшвидше — і як автори, і як рев'юери).

Як провести рев'ю на GitHub:

1. Відкрийте PR → вкладка **Files changed**.
2. Наведіть на рядок → натисніть синій **+** → напишіть коментар. Можна виділити кілька рядків, потягнувши за **+**.
3. Щоб запропонувати конкретну зміну, натисніть іконку **±** (Insert a suggestion). З'явиться блок:

   ````markdown
   ```suggestion
   const cityName = input.value.trim();
   ```
   ````

   Автор PR зможе прийняти її однією кнопкою **Commit suggestion**.
4. Натисніть **Start a review** (а не *Add single comment*), щоб зібрати всі коментарі в одне рев'ю.
5. Угорі натисніть **Review changes** і оберіть результат:

| Варіант | Коли обирати |
|---|---|
| **Comment** | Є питання/думки, але ви не блокуєте і не схвалюєте |
| **Approve** | Усе добре, можна мерджити (дрібні зауваження — необов'язкові) |
| **Request changes** | Є проблеми, які треба виправити до злиття (баг, зламана логіка) |

Після виправлень автор натискає **Resolve conversation** на виправлених коментарях і **Re-request review** (іконка зі стрілками біля імені рев'юера).

### Етикет code review

Рев'ю — це розмова людей, а не компілятора. Той самий зміст можна сказати так, що колега захоче виправити, — або так, що образиться.

**Як давати фідбек (рев'юер):**

| ❌ Погано | ✅ Добре |
|---|---|
| «Це неправильно.» | «Тут, здається, `forEach` не поверне масив — може, `map`?» |
| «Навіщо ти так зробив??» | «Підкажи, будь ласка, чому обрано `var`? Я б використав `const`, бо змінна не перезаписується.» |
| «Жахливі назви змінних.» | «`d` і `x` важко читати. Може, `date` і `temperature`?» |
| (мовчки Request changes без пояснень) | Пояснити, що саме блокує merge і чому |

Корисні правила:

- **Коментуйте код, а не людину:** «цей код» замість «ти».
- **Пояснюйте «чому»**, а не лише «що»: дайте посилання на MDN або приклад.
- **Позначайте важливість.** Поширені префікси:
  - `nit:` — дрібниця, можна не виправляти (`nit: зайвий пробіл`);
  - `question:` — просто питання, не вимога;
  - `suggestion:` — пропозиція покращення;
  - без префікса / `blocker:` — треба виправити до merge.
- **Хваліть хороше:** «Класне рішення з `reduce` 👍» — це теж частина рев'ю.
- **Не переписуйте все під свій смак.** Якщо код правильний, зрозумілий і відповідає домовленостям команди — схвалюйте.

**Як отримувати фідбек (автор PR):**

- Коментар до коду ≠ оцінка вас як людини. Навіть сеньйори отримують по 10 коментарів.
- Дякуйте і відповідайте на **кожен** коментар: «Виправив у abc123», «Гарна ідея, зробив», або аргументовано: «Залишив так, бо API повертає рядок — див. документацію».
- Не погоджуєтеся — обговоріть, а якщо суперечка затягується — переходьте в дзвінок або питайте тімліда.
- Не натискайте **Resolve conversation** на чужих питаннях, поки не відповіли.

> 💡 Абревіатури, які ви зустрінете: **LGTM** — Looks Good To Me (все ок), **PTAL** — Please Take A Look (подивись, будь ласка), **WIP** — Work In Progress, **nit** — nitpick (дрібна прискіпка).

### Злиття PR: які бувають варіанти

Кнопка **Merge pull request** має три режими:

| Режим | Що відбувається | Коли |
|---|---|---|
| Create a merge commit | Усі коміти гілки + окремий merge-коміт | Хочемо зберегти повну історію |
| **Squash and merge** | Усі коміти гілки «стискаються» в один | Найпопулярніше в командах: 1 PR = 1 коміт у `main` |
| Rebase and merge | Коміти переносяться в `main` без merge-коміту | Лінійна історія, просунутий рівень |

Після merge GitHub пропонує **Delete branch** — натискайте, гілка вже не потрібна.

> ⚠️ Якщо GitHub пише **This branch has conflicts that must be resolved** — розв'яжіть конфлікт локально, як в уроці 11: `git switch main && git pull`, потім `git switch feature/x && git merge main`, виправте конфлікт, закомітьте і запуште.

### Branch protection: захищаємо main

Щоб ніхто (навіть випадково) не запушив у `main` без рев'ю, налаштовують **правила захисту гілки**.

**Settings → Branches → Add branch ruleset** (або *Add classic branch protection rule*):

1. Target branches: `main` (або *Include default branch*).
2. Увімкніть **Require a pull request before merging**.
3. **Required approvals: 1** — потрібне хоча б одне схвалення.
4. **Dismiss stale pull request approvals when new commits are pushed** — після нових комітів схвалення скидається.
5. **Require conversation resolution before merging** — усі обговорення мають бути закриті.
6. **Block force pushes** — заборона `git push --force` у `main`.
7. Збережіть правило.

Тепер спроба запушити напряму поверне помилку:

```bash
git push origin main
# remote: error: GH006: Protected branch update failed for refs/heads/main.
# remote: - Changes must be made through a pull request.
```

> ⚠️ Branch protection у **приватних** репозиторіях на безкоштовному тарифі може бути недоступний. Для навчальних проєктів робіть репозиторій **публічним**.

### Issues: задачі в репозиторії

**Issue** — це картка задачі: баг, нова функція, питання. Вкладка **Issues → New issue**.

Хороший Issue містить:

```markdown
**Title:** Показувати помилку, якщо місто не знайдено

## Опис
Зараз при введенні неіснуючого міста екран залишається порожнім.

## Очікувана поведінка
Під полем пошуку з'являється червоний текст "Місто не знайдено".

## Критерії готовності
- [ ] Повідомлення показується при помилці 404
- [ ] Повідомлення зникає при новому успішному пошуку
```

Праворуч можна вказати **Assignees** (виконавець), **Labels** (`bug`, `enhancement`, `good first issue`), **Milestone** (етап, наприклад «MVP»).

Кожен Issue і PR має номер `#N` (спільна нумерація в репозиторії). Написавши `#7` у коментарі чи коміті, ви створите посилання на задачу №7.

### Зв'язуємо PR з Issue

Якщо в **описі PR** написати одне з ключових слів і номер задачі, то після merge у гілку за замовчуванням Issue **закриється автоматично**:

```
Closes #7
Fixes #12
Resolves #3
```

Ключові слова: `close`, `closes`, `closed`, `fix`, `fixes`, `fixed`, `resolve`, `resolves`, `resolved`. Для кількох задач: `Closes #7, closes #8`.

> ⚠️ `Related to #7` або просто `#7` лише створює посилання, але **не закриває** Issue.

### GitHub Projects: дошка задач

**GitHub Projects** — це Kanban-дошка (як Trello або Jira), прив'язана до ваших Issues і PR.

1. На сторінці профілю або організації: **Projects → New project → Board**.
2. Колонки за замовчуванням: **Todo → In Progress → Done**. Можна додати **In Review**.
3. У репозиторії: вкладка **Projects → Link a project**.
4. Додавайте Issues на дошку (у самому Issue праворуч → Projects).
5. Вбудовані **Workflows** (меню `…` → Workflows) автоматично переносять картку в **Done**, коли Issue закривається або PR мерджиться.

Типовий день у команді:

```
Todo → (взяв задачу, призначив себе) → In Progress → (відкрив PR) → In Review → (merge) → Done
```

> 💡 Стендап у команді часто проходить просто «по дошці»: кожен розповідає про свої картки в In Progress і In Review.

## 🛠 Практика в класі

Працюємо **в парах**: студент A — власник репозиторію, студент B — колаборатор. Потім міняємось ролями.

### Завдання 1. Спільний репозиторій, захист main і дошка задач

**Студент A:**

1. Створіть публічний репозиторій `team-shop-cart` з `README.md`.
2. Додайте файли `index.html` і `cart.js`:

```html
<!-- index.html -->
<!DOCTYPE html>
<html lang="uk">
<head>
  <meta charset="UTF-8">
  <title>Shop Cart</title>
</head>
<body>
  <h1>Кошик</h1>
  <p>Відкрийте консоль (F12), щоб побачити результат.</p>
  <script src="cart.js"></script>
</body>
</html>
```

```js
// cart.js
const cart = [
  { title: 'Навушники', price: 1200, qty: 1 },
  { title: 'Чохол', price: 300, qty: 2 },
];

console.log('Товарів у кошику:', cart.length);
```

3. Створіть `.github/pull_request_template.md` (шаблон з теорії), закомітьте й запуште в `main`.
4. **Settings → Collaborators → Add people** → додайте студента B.
5. **Settings → Branches** → правило для `main`: Require a pull request, 1 approval, Require conversation resolution.
6. Створіть дошку **Projects → New project → Board**, прив'яжіть до репозиторію.
7. Створіть два Issues і додайте їх на дошку:
   - `#1` «Порахувати загальну суму кошика» → assignee: B;
   - `#2` «Вивести список товарів у консоль» → assignee: A.

**Студент B:** прийміть запрошення (прийде на пошту або на github.com/notifications) і клонуйте репозиторій.

**Очікуваний результат:** у репозиторії є шаблон PR, `main` захищений, на дошці дві картки в колонці Todo.

<details><summary>Рішення</summary>

```bash
# Студент A — локально
mkdir -p .github
# створюємо .github/pull_request_template.md з текстом шаблону
git add .
git commit -m "chore: add starter files and PR template"
git push

# Перевірка захисту (має завершитись помилкою GH006):
echo "test" >> README.md
git commit -am "test: direct push"
git push
# remote: error: GH006: Protected branch update failed...
git reset --hard HEAD~1   # прибираємо тестовий коміт локально
```

```bash
# Студент B
git clone https://github.com/<student-a>/team-shop-cart.git
cd team-shop-cart
```

</details>

### Завдання 2. Кожен робить свою задачу і відкриває PR

Кожен перетягує свою картку в **In Progress** і працює у своїй гілці.

**Студент B** (Issue #1):

```bash
git switch -c feature/cart-total
```

Додайте в кінець `cart.js` функцію, яка рахує суму, і виведіть результат.

**Студент A** (Issue #2):

```bash
git switch -c feature/print-cart
```

Додайте функцію, яка виводить кожен товар у форматі `Навушники — 1 x 1200 грн`.

Обоє: закомітьте, запуште й відкрийте PR, заповнивши шаблон. В описі обов'язково `Closes #1` / `Closes #2`. Призначте партнера в **Reviewers**.

**Очікуваний результат:** два відкриті PR, кожен пов'язаний з Issue (у правій панелі Development видно Issue).

<details><summary>Рішення</summary>

```js
// Студент B — cart.js (додано в кінець)
const getCartTotal = (items) =>
  items.reduce((sum, item) => sum + item.price * item.qty, 0);

console.log('Загальна сума:', getCartTotal(cart), 'грн');
// Загальна сума: 1800 грн
```

```js
// Студент A — cart.js (додано в кінець)
const printCart = (items) => {
  items.forEach((item) => {
    console.log(`${item.title} — ${item.qty} x ${item.price} грн`);
  });
};

printCart(cart);
// Навушники — 1 x 1200 грн
// Чохол — 2 x 300 грн
```

```bash
git add cart.js
git commit -m "feat: add cart total calculation"   # або "feat: print cart items"
git push -u origin feature/cart-total               # або feature/print-cart
```

Опис PR:

```markdown
## Що зроблено
Додано функцію getCartTotal, яка рахує суму з урахуванням кількості.

## Пов'язана задача
Closes #1

## Як перевірити
1. Відкрити index.html, F12 → Console
2. Бачимо "Загальна сума: 1800 грн"
```

</details>

### Завдання 3. Взаємне code review, виправлення, merge і конфлікт

1. Відкрийте PR партнера → **Files changed**.
2. Залиште **щонайменше 3 коментарі**: одну похвалу, одне питання (`question:`) і одну пропозицію через **suggestion**.
3. Оберіть **Request changes** (навіть якщо код ідеальний — для тренування попросіть, наприклад, додати коментар над функцією).
4. Автор: відповідає на кожен коментар, приймає suggestion кнопкою **Commit suggestion**, решту виправляє локально (`git pull` спочатку — щоб отримати коміт із suggestion!), пушить, натискає **Re-request review**.
5. Рев'юер: перевіряє і натискає **Approve**.
6. Мерджимо обидва PR через **Squash and merge**. Другий PR, швидше за все, отримає **конфлікт** (обоє дописували в кінець `cart.js`) — розв'яжіть його.
7. Перевірте: обидва Issues закрилися автоматично, картки на дошці в **Done**.

**Очікуваний результат:** у `main` є обидві функції, історія `main` має 2 нові коміти (по одному на PR), Issues закриті.

<details><summary>Рішення</summary>

Приклади коментарів рев'ю:

```
👍 Класно, що використано reduce з початковим значенням 0 — порожній кошик не зламається.

question: чи варто округлювати суму, якщо ціни будуть з копійками?

suggestion: можна додати короткий коментар над функцією, що саме вона рахує.
```

Розв'язання конфлікту (автор другого PR):

```bash
git switch main
git pull
git switch feature/print-cart
git merge main
# CONFLICT (content): Merge conflict in cart.js
# Відкриваємо cart.js у VS Code → Accept Both Changes → прибираємо маркери
git add cart.js
git commit -m "merge: resolve conflict with main"
git push
```

Підсумковий `cart.js`:

```js
const cart = [
  { title: 'Навушники', price: 1200, qty: 1 },
  { title: 'Чохол', price: 300, qty: 2 },
];

console.log('Товарів у кошику:', cart.length);

// Рахує загальну суму кошика з урахуванням кількості
const getCartTotal = (items) =>
  items.reduce((sum, item) => sum + item.price * item.qty, 0);

console.log('Загальна сума:', getCartTotal(cart), 'грн');

// Виводить кожен товар окремим рядком
const printCart = (items) => {
  items.forEach((item) => {
    console.log(`${item.title} — ${item.qty} x ${item.price} грн`);
  });
};

printCart(cart);
```

Після merge — локально в обох:

```bash
git switch main
git pull
git branch -d feature/cart-total   # або feature/print-cart
```

</details>

## ❌ Типові помилки початківців

| Помилка | Чому це проблема | Як правильно |
|---|---|---|
| Пушити одразу в `main` | Немає рев'ю, можна зламати робочий код усім | Завжди гілка → PR; увімкнути branch protection |
| Створювати новий PR після кожного коментаря | Обговорення розпорошується між PR | Пушити нові коміти в ту саму гілку — PR оновиться сам |
| Один PR на 30 файлів і 5 різних задач | Неможливо якісно переглянути | Одна задача = одна гілка = один PR |
| Порожній опис PR або «fix» у назві | Рев'юер не розуміє, що і як перевіряти | Заповнювати шаблон: що, навіщо, як перевірити |
| `Related #5` замість `Closes #5` | Issue не закриється автоматично | Ключові слова `Closes / Fixes / Resolves #N` в описі PR |
| Не робити `git pull` після Commit suggestion | Локальна гілка відстає → push відхиляється | Спочатку `git pull`, потім далі працювати |
| Сприймати коментарі як особисту критику | Конфлікти в команді, захисна реакція | Коментар — про код; дякувати, відповідати, обговорювати |
| Рев'юер пише «погано», «переписати» без пояснень | Автор не знає, що саме виправити | Конкретно, з причиною і прикладом |
| Забути видалити гілку після merge | Десятки мертвих гілок у репозиторії | Delete branch на GitHub + `git branch -d` локально |
| Працювати в гілці, створеній від старого `main` | Багато конфліктів при merge | Перед новою гілкою: `git switch main && git pull` |

## 🏠 Домашнє завдання (~4 год)

Здавання: посилання на репозиторії та PR у навчальній системі.

### Завдання 1 (базовий). Свій репозиторій з повним процесом PR — ~1 год

1. У будь-якому своєму репозиторії з попередніх домашніх (або новому `js-practice`) додайте `.github/pull_request_template.md`.
2. Увімкніть branch protection для `main` (Require a pull request).
3. Створіть 2 Issues з описом і критеріями готовності, створіть дошку GitHub Projects з колонками Todo / In Progress / In Review / Done.
4. Виконайте обидві задачі в окремих гілках через окремі PR з `Closes #N`. Задачі можуть бути невеликими (наприклад, «додати функцію `formatPrice`», «оновити README з описом проєкту»).
5. Змерджіть PR самостійно (у налаштуваннях правила кількість approvals поставте 0 або дозвольте адміністратору обхід — **Allow specified actors to bypass**).

### Завдання 2 (середній). Командне рев'ю — ~1.5 год

Об'єднайтеся в трійки (список дає викладач).

1. Кожен відкриває **PR у репозиторій сусіда** (по колу: A → B, B → C, C → A). Через **fork**: fork → гілка → зміна → PR в оригінал. Зміна — нова корисна функція у JS-файлі (наприклад, `isEmail(str)`, `capitalize(str)`, `getAverage(numbers)`) з прикладами виклику.
2. Кожен проводить рев'ю отриманого PR: мінімум 3 коментарі (похвала, питання, suggestion), результат — **Request changes** або **Approve** з поясненням.
3. Кожен виправляє свій PR за коментарями й досягає **Approve**.
4. Власник репозиторію мерджить PR.

### Завдання 3 (середній). Есе-рев'ю — ~0.5 год

У `README.md` свого репозиторію додайте розділ «Мій досвід code review» (8–12 речень): який коментар було найважче прийняти, що нового дізналися від рев'юера, як ви формулювали свої коментарі.

### Завдання 4 (⭐ просунутий). Конфлікт у PR і Draft PR — ~1 год

1. У своєму репозиторії створіть дві гілки від одного `main`, які змінюють **той самий рядок** одного файлу.
2. Відкрийте обидва PR, перший — як **Draft**, потім переведіть у **Ready for review**.
3. Змерджіть перший PR, отримайте конфлікт у другому, розв'яжіть його локально і змерджіть.
4. Додайте в Projects автоматизацію: PR merged → Done.
5. Налаштуйте **Squash and merge** як єдиний дозволений спосіб злиття (Settings → General → Pull Requests).

### Критерії оцінювання

| Критерій | Бали |
|---|:---:|
| Шаблон PR присутній і використовується в усіх PR | 10 |
| Branch protection для `main` увімкнено | 10 |
| Issues мають зрозумілий опис і критерії готовності, є дошка Projects | 15 |
| PR пов'язані з Issues через `Closes #N`, Issues закрилися автоматично | 10 |
| Назви PR і комітів зрозумілі (Conventional Commits) | 10 |
| Рев'ю сусіда: ≥3 конструктивних коментарі, є suggestion, ввічливий тон | 20 |
| Свій PR виправлено за коментарями, відповіді на всі коментарі | 10 |
| Есе «Мій досвід code review» | 5 |
| ⭐ Завдання 4 виконано повністю | 10 |
| **Разом** | **100** |

## ❓ Питання для самоперевірки

1. Що таке Pull Request і чому його називають функцією платформи, а не Git?
2. Чим відрізняється робота через fork від роботи в спільному репозиторії? Коли що обирати?
3. Що таке `upstream` при роботі з fork і навіщо його додавати?
4. Що потрібно зробити, щоб внести зміни в уже відкритий PR після коментарів рев'ю?
5. Які три варіанти завершення рев'ю є на GitHub і коли обирати кожен?
6. Перепишіть коментар «Код поганий, переробити» так, щоб він був конструктивним.
7. Що робить Squash and merge?
8. Що таке branch protection і які правила варто увімкнути для `main`?
9. Як зробити, щоб Issue закрився автоматично після merge PR?
10. Що таке Draft PR?

<details><summary>Відповіді (для викладача)</summary>

1. PR — пропозиція влити зміни з однієї гілки в іншу з можливістю обговорення та рев'ю. У самому Git такої сутності немає — це функція GitHub/GitLab/Bitbucket поверх гілок.
2. Спільний репозиторій: усі мають права запису й пушать гілки в одне репо (команди в компанії). Fork: особиста копія репо у своєму акаунті, права запису в оригінал не потрібні (open source, зовнішні контрибутори).
3. `upstream` — додатковий remote, що вказує на оригінальний репозиторій. Потрібен, щоб підтягувати свіжі зміни з оригіналу у свій fork (`git pull upstream main`).
4. Зробити нові коміти в ту саму гілку і `git push`. PR оновиться автоматично. Новий PR не потрібен.
5. Comment — питання без рішення; Approve — можна мерджити; Request changes — є проблеми, які блокують merge.
6. Наприклад: «Функція `calc` робить і підрахунок, і виведення в консоль — може, розділимо на дві? Так її буде простіше перевикористати. Назву можна зробити зрозумілішою, наприклад `getCartTotal`».
7. Стискає всі коміти гілки в один коміт у `main` — історія `main` стає чистою: один PR = один коміт.
8. Правила, що захищають гілку від небезпечних дій: Require a pull request before merging, Required approvals ≥ 1, Require conversation resolution, Block force pushes, Dismiss stale approvals.
9. Написати в описі PR `Closes #N` (або `Fixes`, `Resolves`); Issue закриється після merge у гілку за замовчуванням.
10. PR у статусі «ще в роботі» — його можна переглядати й коментувати, але не можна змерджити, поки автор не натисне Ready for review.

</details>

## 📚 Корисні ресурси

- [GitHub Docs: About pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)
- [GitHub Docs: Reviewing proposed changes in a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/reviewing-proposed-changes-in-a-pull-request)
- [GitHub Docs: Creating a pull request template](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/creating-a-pull-request-template-for-your-repository)
- [GitHub Docs: Linking a pull request to an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue)
- [GitHub Docs: About protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
- [GitHub Docs: About Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects)
- [GitHub Docs: Fork a repository](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo)
- [Google Engineering Practices: How to do a code review](https://google.github.io/eng-practices/review/reviewer/)
- [Conventional Commits (українською)](https://www.conventionalcommits.org/uk/v1.0.0/)

**Наступний урок:** [13-scope-closures.md](13-scope-closures.md) — Scope, hoisting, closures
