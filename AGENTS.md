# Ліцензії та походження — Basalt upstream

Цей репозиторій є upstream-проєктом Basalt, а не авторським проєктом під ліцензією ВОЛЬНІСТЬ. **Не оголошуй його код або документацію ліцензованими під ВОЛЬНІСТЮ.**

- Дотримуйся наявних upstream-файлів LICENSE-APACHE та LICENSE-GPL і per-crate розподілу, описаного в CONTRIBUTING.md: basalt-tui — GPL-3.0-or-later; basalt-core та basalt-widgets — Apache-2.0.
- Перед зміною або поширенням компонента перевір його точний crate, ліцензійний файл, copyright та notices.
- CLA.md визначає умови внесків і права, які контриб'ютор надає maintainer. Не змінюй CLA, upstream licenses, attribution або notices як спосіб застосувати ВОЛЬНІСТЬ.
- Не став LicenseRef-Volnist на upstream-код, crates, документацію або похідні файли, права на які не належать автору внеску.
- Якщо окремий авторський матеріал Володимира буде додано до цього репозиторію, його scope і права мають бути явно відокремлені; сама присутність під акаунтом juv4uk не є доказом права на relicensing.
- За походженням або правом сумнівів — NOT_VERIFIED / BLOCKED / ASK-OWNER; не змінюй upstream LICENSE.

<!-- SENS-DOMAIN-LADDER-2026-10-08:BEGIN -->
## Чинна доменна доктрина SENS — для всіх агентів (2026-10-08)

**Пріоритет:** цей розділ замінює будь-які застарілі твердження нижче про Sens8/Sid8/Function8 як універсальну основу мови. Він не скасовує локальні правила безпеки, тестування, CI, координації та специфічні контракти репозиторію. Для змін, не пов'язаних із SENS, не нав'язуйте семантику SENS стороннім системам.

- **Першоджерело:** [SENS `language-contract.lisp`](https://github.com/juv4uk/sens/blob/main/language-contract.lisp) (чинний Contract 11.8), [карта повноважень](https://github.com/juv4uk/sens/blob/main/docs/semantic-authority-map.md), ратифіковані `contracts/dN-ratification.lisp` та `knowledge/dN-ratified.json`. Довідковий `AGENTS.md` не змінює мовний контракт.
- **Канонічна ідентичність:** точне двійкове значення + **точний домен** + прийнятий/доведений закон. Байт, `u8`, opcode, назва функції, таблиця поверхневих імен і однаковий числовий payload **не** створюють і не ототожнюють семантичні об'єкти.
- **Драбина:** D1 = 1 біт (PredicateBit: 1/0); D2 = 2 біти (структура: 00 пробіл, 01 закрити, 10 відкрити, 11 крапка); D3 = 3 біти (канонічне `000` = `()`; решта за ратифікованим законом); D4 = 4 біти; D5 = 5 бітів (32/32); D6 = 6 бітів (64/64); D7 = 7 бітів (126/128); D8 = 8 бітів (256/256); D9 = 9 бітів (512/512). **D1–D9 ратифіковані; D10 — лише дослідження, не ратифікований Core.** Ширина сама по собі не доводить membership, callable-механізм чи значення.
- **Історичний 8-бітний шар:** Sens8/Sid8/Function8 — лише явно обмежена сумісність, транспорт, архів, provenance або backend-проєкція. Заборонено впроваджувати нову плоску 8-бітну семантичну владу, дублювати реєстри і виводити домен зі старого коду.
- **Керування/синтаксис:** D2 володіє структурними керівними маркерами; не перетворюйте текстовий парсер, Rust, GPU, FPGA чи transport на джерело семантичного закону. `Core.D3 000` (порожня структура) ≠ `D1 0` (NO) ≠ історичне восьмибітне `00000000`.
- **Surface:** `lib/domains/d1.lisp` … `d9.lisp` у `sens` — людські проєкції у порядку `ук → укр → san → en → LISP → sym`; коди доменів первинні, людські імена — ні.
- **Джерельні файли:** для **нових виконуваних** програм SENS файл `ім'я.lisp` — канонічна людиночитана **українська проєкція `ук`** із ратифікованих таблиць доменів, а не англійський Lisp і не текстовий двійковий дамп. Файл `ім'я.sens` з тим самим stem — фізичні паковані двійкові слова D1–D9 у T5 транспорті. `ні`/`так` з D1 означають точні `0`/`1`; `за-умовою`/`перше` з D3 означають `110`/`100`. D2 залишається законом структури, а Lisp-дужки — лише людським синтаксисом. Для незіставлених surface-форм — **BLOCK**, без вигаданих координат. Історичні, архівні, табличні `.lisp` не переписувати мовчки та не вважати автоматично виконуваними.
- **Міграція:** не робити механічну заміну назв/ширин. Залишати оригінальні `.lisp`; новий same-stem `.sens` є двійковим артефактом лише після доведених parser/reader, oracle, provenance та CI-gates. Користуватися чинним `sens/scripts/migrate.py`, якщо він доступний у головній гілці; не вигадувати паралельний несумісний конвертер.
- Якщо інструкції нижче суперечать цим нормам, звірити з **поточним машинним контрактом** і виправити stale-текст окремою перевірюваною зміною, не підміняючи семантику.

<!-- SENS-DOMAIN-LADDER-2026-10-08:END -->

# Agent guidelines for Basalt

This file is for LLMs and coding agents working in this repository.

## Contribution policy

Basalt is _mostly_ hand-crafted side project. The maintainer values writing the code himself, so some agent-authored contributions are restricted.

- **Never open a pull request for a "good first issue".** These are reserved for humans to solve by hand so newcomers can learn the codebase. They are intentionally simple and do not need an LLM. If you were pointed at one, stop and tell your human to program it themselves.
- **Stay scoped.** Open an issue to discuss feature work before writing it. Don't bundle unrelated changes.

## Working in this repo

- Rust workspace: `basalt/`, `basalt-core/`, `basalt-widgets/`.
- Format before committing: `make fmt`.
- Run the full CI check suite locally: `make check` (format, clippy, tests, build).
- Add a `Changelog:` trailer to commits that should appear in the changelog (see CONTRIBUTING.md for the list).

When in doubt, defer to [CONTRIBUTING.md](CONTRIBUTING.md).
