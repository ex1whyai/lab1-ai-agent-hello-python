# Архітектура AI-агента

Цей документ описує поточну структуру агента `build-engineer`, його skills і prompt-команди. Посилання визначають розташування їхніх інструкцій у репозиторії.

## Які проблеми вирішує агент

Агент стандартизує створення мінімального Python Hello World і автоматизує повторювані кроки локальної збірки та CI/CD:

- створює пакет `hello` у `src/` із функціями `add(a, b)` і `main()`;
- налаштовує відтворюване середовище `venv`, запускові скрипти, pytest та збірку PyInstaller;
- готує GitHub Actions для Windows, Linux і macOS, залишаючи логіку збірки й тестування у `ci.bat` та `ci.sh`;
- перевіряє результати кроків і веде append-only журнал;
- повторно використовує наявні файли, не дублює конфігурації та зупиняється на першій помилці.

## Skills

| Skill | Призначення та вхід | Вихід | Перевірки |
|---|---|---|---|
| `.github/skills/project-scaffold/SKILL.md` | Створює мінімальний Python-пакет; приймає `language: python` і назву проєкту (типово `hello`). | `src/hello/__init__.py`, `main.py`, `__main__.py`, каталоги `tests/`, `docs/` і розділ запуску в README. | `src/hello/main.py` існує; `PYTHONPATH=src python -m hello` виводить `Hello, World!` і повертає код `0`. |
| `.github/skills/build-and-test/SKILL.md` | Після scaffold налаштовує залежності, тестування, запуск і збірку Python-проєкту. | `requirements*.txt`, `pytest.ini`, `run.sh`, `run.bat`, `ci.sh`, `ci.bat`, `tests/test_basic.py`. | Платформний CI-скрипт успішний; `test_BasicAddition` проходить; виконуваний файл у `dist/` існує і запускається; артефакти ігноруються Git. |
| `.github/skills/github-actions/SKILL.md` | Перевіряє `ci.sh`, `ci.bat` і наявну конфігурацію перед створенням workflow. | `.github/workflows/ci.yml` з однією матричною job для трьох ОС і завантаженням `dist/`. | YAML валідний; тригери, матриця, виклики скриптів і artifact відповідають вимогам; inline-збірки, тести та секрети відсутні. |

## Commands

| Command | Призначення та пов'язаний skill |
|---|---|
| `git-init` | Перевіряє Git-репозиторій, безпечно доповнює `.gitignore`, показує статус і гілку; skill не викликає. |
| `create-project` | Викликає `project-scaffold` з `language: python`, `project_name: hello`. |
| `create-build` | Викликає `build-and-test` для requirements, скриптів, тесту й PyInstaller. |
| `create-actions` | Викликає `github-actions` для `.github/workflows/ci.yml`. |
| `check` | У режимі лише читання перевіряє manifest, skills, commands, проєкт, CI та журнал; запускає CI тільки в ізольованому середовищі. |
| `log` | Додає один запис про щойно виконану дію в кінець `docs/ai-log.md`, не змінюючи попередні записи. |
| `init` | Orchestrator: перевіряє передумови та викликає `git-init` → `create-project` → `create-build` → `create-actions` → `check`. |

## Дані між етапами

`init` передає між командами назву проєкту (`hello`), мову (`python`), список створених або змінених файлів, статус попереднього кроку та результати його перевірок. `create-project` передає структуру `src/hello/` і README; `create-build` використовує її та передає скрипти, pytest-конфігурацію й результати тестування; `create-actions` використовує CI-скрипти та передає результат перевірки workflow. `check` повертає таблицю PASS/FAIL із доказами.

Кожна команда записує фактичні запит, файли, перевірки та помилки в `docs/ai-log.md`. `init` перевіряє, чи запис уже створила викликана команда, щоб не додавати дублікат; результат `check` журналюється окремо через `log`, оскільки `check` не змінює файлів.

## Як orchestrator обробляє помилки

Перед запуском `init` перевіряє Git-репозиторій, Python 3, manifest, усі skills і prompt-файли, включно з журналом. Після кожної команди він перевіряє код завершення, очікувані файли та результат команди перевірки. На першій невдачі не запускає наступний етап, записує помилку, причину й потрібне виправлення та повідомляє користувача; автоматично не приховує помилку і не оголошує успіх.

Команда `check` працює лише на читання в робочому дереві. CI запускається тільки в ізольованому тимчасовому середовищі поза ним; якщо ізоляція недоступна, перевірка позначається як невдала. Повторний запуск не перезаписує сумісні наявні файли й не дублює конфігурацію. Успіх `init` можливий лише після фінального `check: PASSED`.

## Взаємодія manifest → skills → commands → orchestrator

| Етап | Роль і взаємодія |
|---|---|
| Manifest | `.github/agents/build-engineer.agent.md` визначає роль build/CI-інженера, область відповідальності, дозволені skills/commands, заборони, порядок роботи та критерії завершення. |
| Skills | Три `SKILL.md` задають конкретні входи, виходи, ідемпотентність, перевірки та типові помилки для scaffold, збірки/тестів і GitHub Actions. |
| Commands | `.github/prompts/*.prompt.md` задають передумови, дії, очікувані файли, перевірки й повідомлення про помилки для кожного кроку; `create-*` викликають відповідні skills. |
| Orchestrator | `init.prompt.md` перевіряє передумови, запускає команди у визначеному порядку, передає їхні результати, журналює кроки та зупиняється на першій помилці. Завершальний `check` є read-only і має повернути `PASSED`. |

## Файл → роль

| Файл або каталог | Роль |
|---|---|
| `.github/agents/build-engineer.agent.md` | Custom agent manifest Copilot: роль, інструменти, межі, правила та критерії успіху. |
| `.github/skills/project-scaffold/SKILL.md` | Створення мінімального пакета Hello World. |
| `.github/skills/build-and-test/SKILL.md` | Налаштування `venv`, скриптів, pytest і PyInstaller. |
| `.github/skills/github-actions/SKILL.md` | Створення та перевірка workflow CI. |
| `.github/prompts/git-init.prompt.md` | Безпечна перевірка Git і доповнення `.gitignore`. |
| `.github/prompts/create-project.prompt.md` | Запуск skill `project-scaffold`. |
| `.github/prompts/create-build.prompt.md` | Запуск skill `build-and-test`. |
| `.github/prompts/create-actions.prompt.md` | Запуск skill `github-actions`. |
| `.github/prompts/check.prompt.md` | Read-only аудит структури, конфігурацій, тестів і CI. |
| `.github/prompts/log.prompt.md` | Append-only запис завершеної дії в журнал. |
| `.github/prompts/init.prompt.md` | Orchestrator усіх етапів у фіксованій послідовності. |
| `.github/workflows/ci.yml` | Матриця GitHub Actions; делегує збірку і тести тільки `ci.sh`/`ci.bat`. |
| `ci.sh`, `ci.bat` | Платформні скрипти встановлення залежностей, pytest і збірки PyInstaller. |
| `src/hello/__main__.py` | Точка входу `python -m hello`, що викликає `main()` із `hello.main`. |
| `docs/ai-log.md` | Append-only журнал запитів, результатів, перевірок і виправлень. |
