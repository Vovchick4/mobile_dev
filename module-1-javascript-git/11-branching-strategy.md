# Урок 11. Гілки, конфлікти, Branching strategy

> **Модуль 1. Фундамент JavaScript та Git** · Аудиторно: 2 год · Самостійно: 4 год

## 🎯 Мета уроку

Навчитися працювати в гілках так, як це роблять у командах: розробляти кожну задачу окремо від стабільного коду, зливати зміни, спокійно розв'язувати конфлікти та розуміти, яку стратегію гілкування (branching strategy) обирають компанії і чому.

**Після уроку студент зможе:**

- пояснити, що таке гілка (branch) і `HEAD`;
- створювати, перемикати, перейменовувати та видаляти гілки через `git switch` і `git branch`;
- зливати гілки (`git merge`) і розрізняти fast-forward та 3-way merge;
- крок за кроком розв'язувати merge-конфлікти;
- порівняти GitHub Flow, Git Flow і trunk-based development та правильно називати гілки;
- виконати базовий `git rebase` і пояснити, коли його **не можна** використовувати.

## 📋 Передумови

- Урок 09: `status`, `add`, `commit`, `log`, `diff`.
- Урок 10: GitHub, SSH, `push` / `pull`.
- VS Code з відкритим терміналом.

## ⏱ План заняття (для викладача)

| Час | Етап | Що робимо |
|---|---|---|
| 0:00–0:10 | Вступ | Навіщо гілки: «паралельні всесвіти» для задач; що таке `HEAD` |
| 0:10–0:25 | Теорія + демо | `git branch`, `git switch`, `git switch -c`, видалення, push гілки |
| 0:25–0:45 | Теорія + Практика 1 | Merge: fast-forward і 3-way |
| 0:45–1:10 | Теорія + Практика 2 | Merge-конфлікти: штучно створюємо і розв'язуємо разом |
| 1:10–1:30 | Теорія | Branching strategies: GitHub Flow, Git Flow, trunk-based; іменування гілок |
| 1:30–1:50 | Теорія + Практика 3 | Rebase: що це, золоте правило, демо |
| 1:50–2:00 | Підсумки | Питання, пояснення домашнього завдання |

## 📖 Теорія

### 1. Що таке гілка

Уявіть, що ви пишете курсову і хочете спробувати зовсім інший вступ, але не зіпсувати робочу версію. Ви робите **чернетку-копію**, експериментуєте, і якщо вийшло добре — переносите в основну версію. **Гілка** (branch) у Git — це така чернетка, тільки без копіювання файлів.

Технічно гілка — це просто **вказівник на коміт** (наклейка з назвою). Коли ви комітите, наклейка поточної гілки пересувається на новий коміт. `HEAD` — вказівник «де я зараз», зазвичай вказує на поточну гілку.

```
                  main
                   ↓
A ── B ── C ── D        ← HEAD -> main
          \
           E ── F
                ↑
          feature/cart
```

Тут коміти `E` і `F` існують лише в гілці `feature/cart` — `main` про них не знає.

Навіщо гілки в команді:

- `main` завжди **стабільна** і готова до релізу;
- кожна задача (фіча, баг) — в окремій гілці, незавершена робота нікому не заважає;
- кілька людей працюють паралельно;
- зміни з гілки перевіряють (code review — урок 12) перед тим, як злити в `main`.

### 2. Основні команди

```bash
git branch                      # список локальних гілок (* — поточна)
# * main

git branch feature/cart         # створити гілку (але залишитись на поточній)
git switch feature/cart         # перейти на гілку
# Switched to branch 'feature/cart'

git switch -c feature/discount  # створити І одразу перейти (найчастіше)
# Switched to a new branch 'feature/discount'

git switch main                 # повернутись на main
git switch -                    # перейти на попередню гілку (як "назад")

git branch -m feature/cart feature/shopping-cart   # перейменувати
git branch -d feature/discount  # видалити (лише якщо вже злита)
git branch -D feature/discount  # примусово видалити (втратите незлиті коміти!)

git branch -v                   # гілки + останній коміт кожної
git branch -a                   # разом з віддаленими (remotes/origin/...)
```

> 💡 У старих туторіалах ви побачите `git checkout branch` і `git checkout -b branch`. Це робить те саме, але `checkout` має ще купу інших значень. Сучасна команда для гілок — `git switch`.

**Що буде з незакоміченими змінами при перемиканні?** Якщо вони не конфліктують з іншою гілкою — Git «перенесе» їх з собою. Якщо конфліктують — відмовить:

```bash
git switch main
# error: Your local changes to the following files would be overwritten by checkout:
#         cart.js
# Please commit your changes or stash them before you switch branches.
```

Рішення: закомітьте зміни (або тимчасово сховайте через `git stash`, а потім поверніть `git stash pop`).

**Гілки на GitHub:**

```bash
git push -u origin feature/cart        # відправити нову гілку на GitHub
git push origin --delete feature/cart  # видалити гілку на GitHub
git fetch --prune                      # прибрати локальні згадки про видалені віддалені гілки
```

### 3. Merge: fast-forward

**Merge** (злиття) — перенесення змін з однієї гілки в іншу. Правило: **переходимо в гілку, КУДИ зливаємо**, і вказуємо, **ЩО** зливаємо.

```bash
git switch main
git merge feature/cart
```

Якщо після створення `feature/cart` у `main` нічого не змінилося, Git просто **пересуває наклейку** `main` вперед. Це **fast-forward** — новий коміт не створюється.

```
До:                                  Після git merge feature/cart:
A ── B  ← main                       A ── B ── C ── D  ← main, feature/cart
      \
       C ── D  ← feature/cart
```

```bash
git merge feature/cart
# Updating 3f2a1bc..9e8d7c6
# Fast-forward
#  cart.js | 12 ++++++++++++
#  1 file changed, 12 insertions(+)
```

### 4. Merge: 3-way (з merge-комітом)

Якщо **обидві** гілки отримали нові коміти, «просто пересунути» не вийде. Git бере три точки — спільного предка (`B`) і кінці обох гілок (`E`, `D`) — і створює новий **merge commit** `M`, у якого два батьки. Звідси назва **3-way merge**.

```
До:                                  Після git merge feature/cart:
A ── B ── E  ← main                  A ── B ── E ────── M  ← main
      \                                    \           /
       C ── D  ← feature/cart               C ── D ───┘  ← feature/cart
```

```bash
git switch main
git merge feature/cart
# Відкриється редактор з повідомленням "Merge branch 'feature/cart'" — збережіть і закрийте
# Merge made by the 'ort' strategy.
#  cart.js | 12 ++++++++++++
#  1 file changed, 12 insertions(+)

git log --oneline --graph
# *   a7b8c9d (HEAD -> main) Merge branch 'feature/cart'
# |\
# | * 9e8d7c6 (feature/cart) feat(cart): add total calculation
# | * 5d4c3b2 feat(cart): add cart items list
# * | 1f2e3d4 docs: update readme
# |/
# * 3f2a1bc chore: add gitignore
```

| | Fast-forward | 3-way merge |
|---|---|---|
| Коли | У цільовій гілці не було нових комітів | Обидві гілки розійшлися |
| Новий коміт | Ні | Так, merge commit з двома батьками |
| Історія | Лінійна | Видно «розгалуження і злиття» |
| Примусово створити merge commit | `git merge --no-ff feature/x` | — |

> 💡 `--no-ff` використовують, щоб в історії завжди було видно, що набір комітів був окремою фічею.

Після злиття гілку зазвичай видаляють: `git branch -d feature/cart`.

### 5. Merge-конфлікти: крок за кроком

**Конфлікт** виникає, коли в обох гілках змінено **ті самі рядки** одного файлу, і Git не може сам вирішити, яка версія правильна. Аналогія: двоє редакторів виправили одне й те саме речення по-різному — вирішити має людина.

> 💡 Конфлікт — це **не помилка** і не поломка. Це звичайна частина командної роботи. Нічого не втрачено.

**Відтворимо конфлікт.** У `main` є файл `cart.js`:

```js
const DELIVERY_PRICE = 50;
```

Ви в гілці `feature/free-delivery` змінили рядок на `const DELIVERY_PRICE = 0;` і закомітили. Тим часом у `main` хтось змінив його на `const DELIVERY_PRICE = 70;`.

**Крок 1. Запускаємо merge і бачимо конфлікт:**

```bash
git switch main
git merge feature/free-delivery
# Auto-merging cart.js
# CONFLICT (content): Merge conflict in cart.js
# Automatic merge failed; fix conflicts and then commit the result.
```

**Крок 2. Дивимось, які файли в конфлікті:**

```bash
git status
# On branch main
# You have unmerged paths.
#   (fix conflicts and run "git commit")
#   (use "git merge --abort" to abort the merge)
#
# Unmerged paths:
#   (use "git add <file>..." to mark resolution)
#         both modified:   cart.js
```

**Крок 3. Відкриваємо файл — Git позначив конфлікт маркерами:**

```js
<<<<<<< HEAD
const DELIVERY_PRICE = 70;
=======
const DELIVERY_PRICE = 0;
>>>>>>> feature/free-delivery
```

| Маркер | Значення |
|---|---|
| `<<<<<<< HEAD` | початок версії з **поточної** гілки (куди зливаємо, тут `main`) |
| `=======` | розділювач |
| `>>>>>>> feature/free-delivery` | кінець версії з гілки, **яку** зливаємо |

**Крок 4. Вирішуємо, яким має бути результат**, і редагуємо файл вручну — **видаляємо всі маркери**. Можна залишити одну версію, обидві або написати третю. Наприклад, домовились із командою: безкоштовна доставка від 1000 грн:

```js
const DELIVERY_PRICE = 70;
const FREE_DELIVERY_FROM = 1000;
```

> 💡 У VS Code над конфліктом з'являються кнопки **Accept Current Change** / **Accept Incoming Change** / **Accept Both Changes** / **Compare Changes**, а також кнопка **Resolve in Merge Editor**. Current — це `HEAD`, Incoming — гілка, яку зливаєте.

**Крок 5. Перевіряємо, що код працює** (запускаємо `node cart.js`, відкриваємо сторінку). Шукаємо, чи не лишились маркери:

```bash
git diff --check     # покаже рядки з забутими маркерами конфлікту
```

**Крок 6. Позначаємо конфлікт розв'язаним і завершуємо merge:**

```bash
git add cart.js
git commit           # повідомлення "Merge branch 'feature/free-delivery'" вже підготовлено
```

**Передумали зливати?** До коміту можна все скасувати і повернутись до стану «до merge»:

```bash
git merge --abort
```

> 💡 Як зменшити кількість конфліктів: робіть маленькі гілки, які живуть 1–2 дні; часто підтягуйте свіжий `main` у свою гілку (`git merge main`); домовляйтесь у команді, хто який файл змінює.

### 6. Іменування гілок

Назва гілки має одразу пояснювати, **що** в ній відбувається.

| Префікс | Для чого | Приклад |
|---|---|---|
| `feature/` | нова функціональність | `feature/cart-total` |
| `fix/` | виправлення бага | `fix/negative-quantity` |
| `hotfix/` | терміновий фікс у продакшні | `hotfix/payment-crash` |
| `docs/` | документація | `docs/setup-instructions` |
| `refactor/` | рефакторинг | `refactor/extract-api-client` |
| `chore/` | конфіги, залежності | `chore/update-eslint` |

Правила:

- англійською, маленькими літерами, слова через дефіс (**kebab-case**): `feature/user-profile`, а не `Feature/UserProfile` чи `моя_гілка`;
- коротко, але змістовно: не `feature/new`, не `fix/bug`;
- часто додають номер задачі з трекера: `feature/42-cart-total`;
- префікси збігаються з типами Conventional Commits з уроку 09.

### 7. Branching strategies

**Branching strategy** — домовленість команди про те, які гілки існують, звідки їх створюють і куди зливають. Розглянемо три найпоширеніші.

#### GitHub Flow — просто і швидко

```
main     ──●─────────●───────────●──────────●──
             \       /            \         /
feature/a     ●──●──●              \       /
                              fix/b ●──●──●
```

1. `main` — завжди робоча, з неї можна деплоїти в будь-який момент.
2. Для кожної задачі створюється гілка від `main`: `git switch -c feature/cart`.
3. Коміти → `push` гілки на GitHub.
4. Відкривається **Pull Request** (запит на злиття), колеги роблять code review (детально — урок 12).
5. Після схвалення гілку зливають у `main` і видаляють. Зміни деплояться.

**Саме цю стратегію ми використовуємо в курсі.**

#### Git Flow — для запланованих релізів

```
main      ──●────────────────────●────────●──   (лише релізи: v1.0, v1.1 — теги)
             \                  /        /
hotfix/x      \                /  ●──●──┘
               \              /  /
release/1.0     \        ●──●──●
                 \      /        \
develop    ───────●──●──●──●──●───●──●──
                   \     /
feature/a           ●──●
```

- `main` — лише стабільні релізи (позначаються тегами `v1.0.0`).
- `develop` — інтеграційна гілка, куди зливаються фічі.
- `feature/*` — від `develop` і назад у `develop`.
- `release/*` — підготовка релізу: тестування, фікси, потім злиття в `main` і `develop`.
- `hotfix/*` — термінові виправлення від `main`, зливаються в `main` і `develop`.

Підходить для продуктів з версіями (мобільні застосунки в App Store / Google Play, десктоп-програми, бібліотеки), де реліз проходить перевірку і не може виходити 10 разів на день.

#### Trunk-based development — дуже часта інтеграція

```
main (trunk) ──●──●──●──●──●──●──●──●──●──
                \─●─/  \●/   \─●─/
             (гілки живуть кілька годин, максимум 1–2 дні)
```

- Усі розробники інтегрують зміни в одну головну гілку (**trunk** = `main`) мінімум раз на день.
- Гілки дуже короткі (або коміти напряму в `main` у малих командах).
- Незавершені фічі ховають за **feature flags** (прапорцями — «вимикачами» функцій у коді).
- Обов'язкові автоматичні тести і CI (автоматична перевірка кожної зміни), інакше `main` постійно ламатиметься.

Підхід великих технологічних компаній з потужною автоматизацією.

#### Порівняння

| Критерій | GitHub Flow | Git Flow | Trunk-based |
|---|---|---|---|
| Основні гілки | `main` | `main` + `develop` | `main` (trunk) |
| Допоміжні гілки | `feature/*`, `fix/*` | `feature/*`, `release/*`, `hotfix/*` | дуже короткі або відсутні |
| Тривалість життя гілки | дні | дні–тижні | години–1 день |
| Складність | низька | висока | низька за правилами, висока вимога до дисципліни |
| Частота релізів | часто, безперервно | заплановані версії | безперервно, багато разів на день |
| Потреба в автотестах / CI | бажано | бажано | **обов'язково** |
| Ризик великих конфліктів | середній | високий (довгі гілки) | низький |
| Типове застосування | вебзастосунки, стартапи, open source, навчальні проєкти | мобільні застосунки, бібліотеки з версіями, продукти з релізним циклом | великі продуктові компанії з розвиненим CI/CD |

> 💡 Немає «найкращої» стратегії — є відповідна команді. На співбесіді на стажування часто питають: «Яку branching strategy ви використовували і чому?» Ваша відповідь після курсу: GitHub Flow, бо він простий, `main` завжди робоча, а кожна зміна проходить через Pull Request і review.

### 8. Rebase: основи (обережно!)

**Rebase** («перебазування») — альтернатива merge. Замість merge-коміту Git **переносить ваші коміти** так, ніби ви почали гілку з найсвіжішого `main`.

Аналогія: ви стоїте в черзі, а перед вами з'явилися нові люди. Merge — «запам'ятати, що черга розгалузилась і зійшлась». Rebase — «перейти в кінець оновленої черги».

```
До:                                  Після (на feature/cart) git rebase main:
A ── B ── E  ← main                  A ── B ── E  ← main
      \                                         \
       C ── D  ← feature/cart                    C' ── D'  ← feature/cart
```

```bash
git switch feature/cart
git rebase main
# Successfully rebased and updated refs/heads/feature/cart.

# Тепер злиття в main буде fast-forward, історія лінійна
git switch main
git merge feature/cart
```

Зверніть увагу: `C'` і `D'` — це **нові** коміти з новими хешами (зміни ті самі, але «батьки» інші). Саме тому rebase переписує історію.

Конфлікт під час rebase розв'язується так само, як при merge (редагуємо файл, `git add`), але далі:

```bash
git rebase --continue    # продовжити після розв'язання конфлікту
git rebase --abort       # скасувати rebase і повернутись до стану «до»
```

> ⚠️ **Золоте правило rebase:** ніколи не робіть rebase комітів, які вже запушені в спільну гілку і з якими працюють інші (наприклад, `main`). Ви перепишете історію, яку вже мають колеги, — і в них усе зламається. Rebase — лише для **своєї локальної** гілки (або своєї гілки, з якою більше ніхто не працює).

> ⚠️ Після rebase вже запушеної **власної** гілки звичайний `git push` буде відхилено. Потрібно `git push --force-with-lease` — безпечніший варіант примусового push. Використовуйте лише для своїх гілок і ніколи — для `main`.

| | Merge | Rebase |
|---|---|---|
| Історія | Справжня, з розгалуженнями | Лінійна, «причесана» |
| Нові коміти | Один merge commit | Переписує ваші коміти (нові хеші) |
| Безпека | Безпечний завжди | Небезпечний для спільних гілок |
| Для початківця | ✅ Використовуйте за замовчуванням | Лише для своїх локальних гілок |

## 🛠 Практика в класі

### Завдання 1. Fast-forward і 3-way merge

1. Створіть репозиторій `branching-practice`, у `main` закомітьте `cart.js`:

```js
// Кошик
const cart = [];
console.log('Товарів у кошику:', cart.length);
```

2. Створіть гілку `feature/add-item`, додайте функцію `addItem(title, price)`, що додає `{ title, price }` у `cart`, закомітьте. Злийте в `main` — переконайтесь, що це fast-forward.
3. Створіть гілку `feature/total`, додайте функцію `getTotal()` (сума через `reduce`), закомітьте.
4. Поверніться в `main`, створіть `README.md`, закомітьте.
5. Злийте `feature/total` у `main` і подивіться `git log --oneline --graph`.

Очікуваний результат: крок 2 — `Fast-forward`; крок 5 — `Merge made by the 'ort' strategy.` і в графі видно розгалуження.

<details><summary>Рішення</summary>

```bash
mkdir branching-practice && cd branching-practice
git init
# створюємо cart.js
git add cart.js
git commit -m "feat(cart): add empty cart"

git switch -c feature/add-item
```

```js
// Кошик
const cart = [];

function addItem(title, price) {
  cart.push({ title, price });
}

addItem('Книга', 300);
console.log('Товарів у кошику:', cart.length); // Товарів у кошику: 1
```

```bash
git commit -am "feat(cart): add addItem function"
git switch main
git merge feature/add-item       # Fast-forward
git branch -d feature/add-item

git switch -c feature/total
```

```js
// додаємо в cart.js
function getTotal() {
  return cart.reduce((acc, item) => acc + item.price, 0);
}

console.log('Разом:', getTotal()); // Разом: 300
```

```bash
git commit -am "feat(cart): add total calculation"
git switch main
echo "# Branching practice" > README.md
git add README.md
git commit -m "docs: add readme"
git merge feature/total          # Merge made by the 'ort' strategy.
git log --oneline --graph
git branch -d feature/total
```

`git commit -am` = `git add` для вже відстежуваних файлів + `commit`. Нові (untracked) файли він не додає.

</details>

### Завдання 2. Конфлікт навмисно

1. У `main` у файлі `cart.js` додайте рядок `const CURRENCY = 'UAH';` і закомітьте.
2. Створіть гілку `feature/currency-symbol` від `main`, змініть рядок на `const CURRENCY = '₴';`, закомітьте.
3. Поверніться в `main`, змініть той самий рядок на `const CURRENCY = 'грн';`, закомітьте.
4. Злийте `feature/currency-symbol` у `main`. Розв'яжіть конфлікт так, щоб залишилось `const CURRENCY = '₴';` і додався рядок `const CURRENCY_NAME = 'грн';`.
5. Завершіть merge і перевірте `git log --oneline --graph`.

Очікуваний результат: після кроку 4 — `CONFLICT (content): Merge conflict in cart.js`; після кроку 5 — merge commit у графі, у файлі немає маркерів `<<<<<<<`.

<details><summary>Рішення</summary>

```bash
# крок 1
git commit -am "feat(cart): add currency constant"

# крок 2
git switch -c feature/currency-symbol
# змінюємо на '₴'
git commit -am "feat(cart): use hryvnia symbol"

# крок 3
git switch main
# змінюємо на 'грн'
git commit -am "feat(cart): use currency abbreviation"

# крок 4
git merge feature/currency-symbol
# CONFLICT (content): Merge conflict in cart.js
git status            # both modified: cart.js
```

Редагуємо `cart.js`: прибираємо маркери і залишаємо:

```js
const CURRENCY = '₴';
const CURRENCY_NAME = 'грн';
```

```bash
git diff --check      # порожньо — маркерів немає
node cart.js          # код запускається
git add cart.js
git commit            # зберігаємо підготовлене повідомлення merge-коміту
git log --oneline --graph
git branch -d feature/currency-symbol
```

</details>

### Завдання 3. Rebase своєї гілки

1. Створіть гілку `feature/discount` від `main`, додайте функцію `applyDiscount(percent)`, закомітьте.
2. Поверніться в `main`, внесіть зміну в `README.md`, закомітьте.
3. У гілці `feature/discount` виконайте `git rebase main`.
4. Злийте `feature/discount` у `main`. Яким буде merge?

Очікуваний результат: rebase успішний; merge — `Fast-forward`; `git log --oneline --graph` показує лінійну історію.

<details><summary>Рішення</summary>

```bash
git switch -c feature/discount
# додаємо applyDiscount
git commit -am "feat(cart): add discount function"

git switch main
# змінюємо README.md
git commit -am "docs: describe cart functions"

git switch feature/discount
git rebase main
# Successfully rebased and updated refs/heads/feature/discount.

git switch main
git merge feature/discount     # Fast-forward — бо feature/discount тепер «виростає» з кінця main
git log --oneline --graph      # лінійна історія
```

</details>

## ❌ Типові помилки початківців

| Помилка | Чому так стається | Як правильно |
|---|---|---|
| Комітять задачу прямо в `main` | Забули створити гілку | Перед роботою: `git switch main`, `git pull`, `git switch -c feature/...` |
| Зливають «не туди»: в `feature` замість `main` | Не перевірили, де знаходяться | Спочатку `git switch <куди>`, потім `git merge <що>`; дивіться `git branch` |
| Закомітили файл з маркерами `<<<<<<<` | Не прибрали всі маркери | Шукайте маркери (`git diff --check`), запускайте код перед `git add` |
| Під час конфлікту панікують і видаляють папку | Здається, що «все зламалось» | `git status` підкаже, що робити; `git merge --abort` поверне все як було |
| `git branch -D` видалив незлиту роботу | Примусове видалення | Використовуйте `-d`: Git попередить, якщо гілка не злита |
| `git rebase` гілки `main` або спільної гілки | Не знали золотого правила | Rebase — лише для своїх гілок; для спільних — merge |
| `git push --force` у спільну гілку | Push відхилено після rebase | Не робіть rebase спільних гілок; для своєї — `--force-with-lease` |
| Гілка живе тижнями і має 50 конфліктів | Велика задача без проміжних злиттів | Маленькі задачі, короткі гілки, регулярно `git merge main` у свою гілку |
| Назви гілок `test`, `new`, `vasya-branch` | Немає домовленості про іменування | `feature/…`, `fix/…`, kebab-case, англійською |

## 🏠 Домашнє завдання (~4 год)

> Здача: посилання на публічний GitHub-репозиторій `git-branching-hw`. Усі гілки (крім видалених після злиття) мають бути запушені на GitHub.

### Завдання 1 (базовий). Міні-магазин у гілках

1. Створіть репозиторій `git-branching-hw` з файлами `README.md`, `.gitignore`, `shop.js` (масив товарів `{ id, title, price, category }`, мінімум 6 товарів). Запуште `main` на GitHub.
2. Реалізуйте **кожну** функцію в окремій гілці з правильною назвою, з 1–3 комітами у форматі Conventional Commits:
   - `feature/filter-by-category` — `filterByCategory(products, category)`;
   - `feature/sort-by-price` — `sortByPrice(products, direction)` (без мутації, через `toSorted`);
   - `feature/search` — `searchByTitle(products, query)` (без урахування регістру).
3. Запуште кожну гілку на GitHub (`git push -u origin <branch>`), потім злийте в `main`, запуште `main`.

### Завдання 2 (середній). Конфлікт і його розв'язання

1. Від `main` створіть дві гілки: `feature/price-format` і `fix/price-rounding`. В обох змініть **одну й ту саму** функцію `formatPrice(price)` по-різному (наприклад, перша додає `₴`, друга — округлення до 2 знаків).
2. Злийте першу в `main`, потім другу — отримаєте конфлікт.
3. Розв'яжіть конфлікт так, щоб збереглися **обидві** зміни. Запуште.
4. У `README.md` додайте розділ «Конфлікт»: що конфліктувало, як виглядали маркери (вставте фрагмент у блок коду), яке рішення ви ухвалили і чому.

### Завдання 3 (середній). Порівняння стратегій

Створіть файл `BRANCHING.md` з:

- таблицею порівняння GitHub Flow, Git Flow і trunk-based development (мінімум 6 критеріїв, **своїми словами**);
- трьома уявними проєктами (наприклад: навчальний проєкт команди з 4 студентів; банківський мобільний застосунок з релізами раз на місяць; великий маркетплейс з 200 розробниками) і обґрунтуванням, яку стратегію ви обрали б для кожного;
- переліком правил іменування гілок для вашої «команди».

### Завдання 4 (⭐ просунутий). Rebase на практиці

1. Створіть гілку `feature/cart` (функції `addToCart`, `removeFromCart`, `getCartTotal` — без мутацій, через spread / `filter` / `reduce`), 3 коміти.
2. Поки гілка не злита, додайте 2 коміти в `main`, зокрема такі, що конфліктують з `feature/cart` в одному рядку.
3. Виконайте `git rebase main` у `feature/cart`, розв'яжіть конфлікт (`git rebase --continue`).
4. Злийте в `main` (має бути fast-forward).
5. У `README.md` поясніть, чим ваша історія відрізнялась би, якби ви використали merge, і чому rebase не можна робити для `main`.

**В кінці** додайте в `README.md` вивід команди `git log --oneline --graph --all` (у блоці коду).

**Критерії оцінювання** (100 балів):

- [ ] Завдання 1: 3 гілки з правильними назвами, злиті в `main`, функції працюють — 25 балів
- [ ] Завдання 2: конфлікт відтворено і коректно розв'язано (обидві зміни збережено, немає маркерів), опис у README — 25 балів
- [ ] Завдання 3: `BRANCHING.md` з таблицею і обґрунтованими рішеннями — 20 балів
- [ ] Завдання 4 (⭐): rebase виконано, merge — fast-forward, пояснення є — 15 балів
- [ ] Якість історії: Conventional Commits, атомарні коміти, граф у README, усе запушено — 15 балів

## ❓ Питання для самоперевірки

1. Що таке гілка технічно? Що таке `HEAD`?
2. Чим відрізняються `git switch feature/x` і `git switch -c feature/x`?
3. Коли merge буде fast-forward, а коли — 3-way? Що таке merge commit?
4. Що означають маркери `<<<<<<<`, `=======`, `>>>>>>>`?
5. Перелічіть кроки розв'язання конфлікту. Як скасувати merge, що пішов не так?
6. Чим `git branch -d` відрізняється від `git branch -D`?
7. Назвіть ключові відмінності GitHub Flow, Git Flow і trunk-based development. Яку стратегію використовуємо в курсі і чому?
8. Придумайте назви гілок для задач: «додати темну тему», «виправити падіння при порожньому кошику», «оновити інструкцію запуску».
9. Що робить `git rebase main`? Сформулюйте золоте правило rebase.

<details><summary>Відповіді (для викладача)</summary>

1. Гілка — рухомий вказівник на коміт; при новому коміті вказівник поточної гілки зсувається. `HEAD` — вказівник на поточне положення (зазвичай на поточну гілку).
2. Перша перемикає на існуючу гілку, друга створює нову гілку і перемикає на неї.
3. Fast-forward — якщо цільова гілка не мала нових комітів після відгалуження (Git просто пересуває вказівник). 3-way — якщо обидві гілки мають нові коміти; створюється merge commit з двома батьками.
4. Початок версії поточної гілки (HEAD), розділювач, кінець версії гілки, яку зливаємо.
5. `git status` → відкрити файли з конфліктом → вирішити й прибрати маркери → перевірити код → `git add` → `git commit`. Скасувати: `git merge --abort`.
6. `-d` видаляє лише злиту гілку (безпечно), `-D` — примусово, навіть з незлитими комітами.
7. GitHub Flow: одна `main` + короткі гілки фіч через PR; Git Flow: `main` + `develop` + feature/release/hotfix, для запланованих версійних релізів; trunk-based: усі часто інтегрують у `main`, дуже короткі гілки, feature flags, обов'язковий CI. У курсі — GitHub Flow: простий, `main` завжди робоча, кожна зміна через PR і review.
8. Напр. `feature/dark-theme`, `fix/empty-cart-crash`, `docs/update-setup-guide`.
9. Переносить коміти поточної гілки так, ніби вона починається з останнього коміту `main` (створює нові коміти з новими хешами, історія лінійна). Золоте правило: не робити rebase комітів, які вже опубліковані в спільній гілці, з якою працюють інші.

</details>

## 📚 Корисні ресурси

- [Pro Git (укр.) — розділ «Галуження в Git»](https://git-scm.com/book/uk/v2)
- [Pro Git — Basic Branching and Merging](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging)
- [Pro Git — Rebasing](https://git-scm.com/book/en/v2/Git-Branching-Rebasing)
- [git-scm.com — git switch](https://git-scm.com/docs/git-switch) · [git merge](https://git-scm.com/docs/git-merge) · [git rebase](https://git-scm.com/docs/git-rebase)
- [GitHub Docs — GitHub flow](https://docs.github.com/en/get-started/using-github/github-flow)
- [GitHub Docs — Resolving a merge conflict using the command line](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/addressing-merge-conflicts/resolving-a-merge-conflict-using-the-command-line)
- [Vincent Driessen — A successful Git branching model (Git Flow)](https://nvie.com/posts/a-successful-git-branching-model/)
- [Trunk Based Development](https://trunkbaseddevelopment.com/)
- [Learn Git Branching — інтерактивний тренажер](https://learngitbranching.js.org/)

**Наступний урок:** [12-pull-requests-teamwork.md](12-pull-requests-teamwork.md) — Pull Requests та командна розробка
