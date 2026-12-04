---
name: build-and-test
description: Налаштовує Python venv, скрипти запуску та CI, pytest і збірку PyInstaller з перевіркою виконуваного файлу на Linux, macOS і Windows.
---

# Build and Test

## Призначення і коли застосовувати

Застосовуй цей skill після створення каркаса Python-проєкту, щоб підготувати відтворюване локальне середовище, запуски, тести та збірку виконуваного файлу. Він створює `ci.sh` і `ci.bat`, які виконують локальні перевірки й збирають `hello`; GitHub Actions workflow налаштовується окремо.

## Вхід

Очікується структура, створена skill `project-scaffold`:

- `src/hello/__init__.py`
- `src/hello/main.py` з `add(a, b)` та `main()`
- `src/hello/__main__.py`, який делегує виклик `main()` і забезпечує запуск через `python -m hello`
- каталоги `tests/` і `docs/`
- README з розділом про запуск

Перед змінами перевір існування та вмісту файлів і підтвердь, що `src/hello/main.py` можна запустити з `PYTHONPATH=src`. Якщо структура або потрібні функції відсутні, зупинись і повідом, що спершу потрібно виправити етап scaffold.

## Що створює або оновлює

Створюй відсутні файли; наявні оновлюй лише після перевірки їхнього вмісту й без дублювання.

- `requirements.txt` — залежності часу виконання. Якщо вони відсутні, залиш файл порожнім із пояснювальним коментарем.
- `requirements-dev.txt` — включає `-r requirements.txt` та залежності розробки `pytest>=7` і `pyinstaller`.
- `pytest.ini` — містить:

  ```ini
  [pytest]
  pythonpath = src
  testpaths = tests
  ```

- `run.sh` — Bash-скрипт: `#!/usr/bin/env bash`, `set -euo pipefail`, створює `.venv` через `python3 -m venv .venv`, активує `.venv/bin/activate`, встановлює `requirements.txt` і запускає `PYTHONPATH=src python -m hello`.
- `run.bat` — Windows `cmd.exe`-скрипт: створює `.venv` через `python -m venv .venv`, активує її через `call .venv\Scripts\activate.bat`, встановлює `requirements.txt`, задає `PYTHONPATH=src` та запускає `python -m hello`. Перевіряй `errorlevel` після кожної команди; при ненульовому коді заверши скрипт із ненульовим кодом.
- `ci.sh` — Bash-скрипт із shebang `#!/usr/bin/env bash` і `set -euo pipefail`. Він створює та активує `.venv`, встановлює `requirements-dev.txt`, запускає `python -m pytest -v`, збирає `src/hello/main.py` командою PyInstaller в `dist/hello`, перевіряє наявність і запуск `dist/hello`, а помилки повертає як ненульовий код.
- `ci.bat` — `cmd.exe`-скрипт із відповідною послідовністю: створення й активація `.venv` через `call .venv\Scripts\activate.bat`, встановлення `requirements-dev.txt`, `python -m pytest -v`, збірка PyInstaller у `dist\hello.exe`, перевірка існування та запуск виконуваного файла. Перевіряй `errorlevel` після кожного кроку та заверши ненульовим кодом при будь-якій помилці.
- `tests/test_basic.py` — імпортує `add` з `hello.main` і містить тест:

  ```python
  from hello.main import add


  def test_BasicAddition():
      assert add(2, 3) == 5
  ```

Команда PyInstaller має використовувати поточний Python середовища: `python -m PyInstaller --noconfirm --clean --onefile --name hello --distpath dist src/hello/main.py`. На Windows очікуваний файл — `dist\hello.exe`, на Linux і macOS — `dist/hello`.

На Linux і macOS встанови виконуваний біт для `ci.sh`. Якщо файл уже є в Git index, використовуй `git update-index --chmod=+x ci.sh`. Якщо його ще немає в index, додай лише `ci.sh` через `git add ci.sh`, після чого виконай `git update-index --chmod=+x ci.sh`; не додавай інші файли та не створюй коміт.

## Вимоги кросплатформності

- `ci.sh` має бути Bash-скриптом із shebang та `set -euo pipefail`; активація venv — `.venv/bin/activate`. Познач `ci.sh` виконуваним для Git через `git update-index --chmod=+x ci.sh`.
- `ci.bat` має працювати в `cmd.exe`; активація venv — `call .venv\Scripts\activate.bat`. Перевіряй `errorlevel` одразу після кожної команди, щоб помилка не була прихована наступним кроком.
- Для `run.sh` і `ci.sh` використовуй POSIX-шлях `.venv/bin/activate`; для `.bat` — Windows-шлях `.venv\Scripts\activate.bat` із `call`.
- Не припускай, що `dist/hello` має однакове розширення на всіх платформах: перевіряй `dist/hello` на Linux/macOS і `dist\hello.exe` на Windows.
- Під час CI-збірки перевіряй, що запуск виконуваного файла успішний; повертай ненульовий код при помилці pytest, PyInstaller, перевірки файла або запуску.

## Ідемпотентність

1. Перед зміною прочитай наявний файл.
2. Якщо вміст уже відповідає вимогам, залиш файл без змін.
3. Якщо файла немає, створи його з потрібним мінімальним вмістом.
4. Якщо в наявному файлі є інші налаштування або логіка, збережи їх і доповни лише відсутні елементи, якщо це можна зробити безпечно. Інакше опиши конфлікт і зупинись, не перезаписуй файл.
5. Не додавай вдруге залежності, pytest-параметри, кроки скриптів чи тест `test_BasicAddition`.

## Перевірки

Виконай перевірки на відповідній платформі й зафіксуй результати:

- Linux/macOS: `./ci.sh` завершується з кодом `0`.
- Windows `cmd.exe`: `ci.bat` завершується з кодом `0`.
- Вивід `python -m pytest -v` містить `test_BasicAddition` і статус `PASSED`.
- Існує та запускається `dist/hello` на Linux/macOS або `dist\hello.exe` на Windows.
- `git check-ignore build/ dist/` підтверджує, що `build/` і `dist/` ігноруються Git; перевір також, що вони не відстежуються.

Не називай перевірку успішною, якщо команда не запускалася або повернула ненульовий код. Якщо платформа недоступна, вкажи це у звіті, а не видавай неперевірений результат за успішний.

## Приклад входу та очікуваний результат

Вхід:

```text
Структура project-scaffold існує; налаштуй запуск, pytest і PyInstaller для Python-проєкту hello.
```

Очікуваний результат: створено або безпечно доповнено requirements-файли, `pytest.ini`, скрипти `run` і `ci`, та `tests/test_basic.py`. `./ci.sh` або `ci.bat` проходить тест `test_BasicAddition`, створює і запускає платформний `dist/hello[.exe]`, а `build/` і `dist/` ігноруються Git.

## Типові помилки та виправлення

- **Неправильний шлях активації venv у Windows:** використовуй `call .venv\Scripts\activate.bat` у `cmd.exe`, а не POSIX-шлях `.venv/bin/activate`. Перевір `errorlevel` після активації. Якщо команда все одно не працює, зупинись і повідом її помилку; не переходь до встановлення залежностей.
- **Тест не знайдено або імпорт `hello` завершується помилкою через відсутній `pythonpath`:** перевір, що в `pytest.ini` є `[pytest]`, `pythonpath = src` та `testpaths = tests`, а імпорт у тесті — `from hello.main import add`. Внеси лише відсутнє налаштування, не дублюй секції, після цього повтори `python -m pytest -v`.
