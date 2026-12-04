---
name: github-actions
description: Створює та перевіряє мінімальний GitHub Actions workflow з однією матричною job для Linux, Windows і macOS, який запускає CI-скрипти проєкту.
---

# GitHub Actions

## Призначення

Застосовуй цей skill, коли потрібно створити або перевірити `.github/workflows/ci.yml` для Python-проєкту. Workflow координує CI на Linux, Windows і macOS, але не містить логіки встановлення залежностей, тестування чи збірки: цю роботу виконують `ci.sh` і `ci.bat`.

## Вхід

Перед створенням workflow перевір наявність та вміст:

- `.github/copilot-instructions.md` — обмеження проєкту;
- `ci.sh` — виконуваний CI-скрипт для Linux/macOS;
- `ci.bat` — CI-скрипт для Windows;
- `.github/workflows/ci.yml` — поточний workflow, якщо вже існує.

Якщо `ci.sh` або `ci.bat` відсутній, повідом про відсутню передумову і зупинись; ці скрипти створюються skill `build-and-test`. Не додавай збірку чи тестування безпосередньо до workflow.

## Вихід

Створи або безпечно доповни лише `.github/workflows/ci.yml`. Він має містити такі властивості:

- Тригери `push` і `pull_request`, кожен лише для гілок `develop` та `master`.
- Рівно одну job із `strategy.fail-fast: false` та `strategy.matrix.os`, що містить рівно `ubuntu-latest`, `windows-latest` і `macos-latest`.
- Кроки в такому порядку:
  1. `actions/checkout`;
  2. `actions/setup-python` з версією Python, сумісною з проєктом;
  3. один умовний виклик `./ci.sh` для Linux/macOS або `ci.bat` для Windows із `shell: cmd`;
  4. `actions/upload-artifact` для `dist/`, з іменем, що містить `${{ matrix.os }}`.
- Для Windows-кроку вкажи `shell: cmd`; для Linux/macOS виконуй `./ci.sh`.
- Не додавай до `ci.yml` жодних inline-команд збірки, тестів, встановлення залежностей чи інших shell-команд. Крок запуску CI має виконувати лише відповідний скрипт.
- Не додавай секретів, посилань на secrets context або чутливих значень.

Приклад структури workflow:

```yaml
name: CI

on:
  push:
    branches: [develop, master]
  pull_request:
    branches: [develop, master]

jobs:
  ci:
    strategy:
      fail-fast: false
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.x"
      - name: Run CI on Windows
        if: matrix.os == 'windows-latest'
        shell: cmd
        run: ci.bat
      - name: Run CI on Linux and macOS
        if: matrix.os != 'windows-latest'
        run: ./ci.sh
      - uses: actions/upload-artifact@v4
        with:
          name: hello-${{ matrix.os }}
          path: dist/
          if-no-files-found: error
```

Не додавай копії кроків для кожної ОС: матриця запускає одну job для кожного її значення. Не змінюй зазначені три ОС, гілки або порядок кроків без явної вимоги користувача.

## Перевірки

Перед звітом підтвердь:

1. YAML workflow синтаксично валідний; за наявності використовуй `actionlint` або перевірений YAML-валідатор.
2. Є рівно одна job; матриця містить усі три значення `ubuntu-latest`, `windows-latest`, `macos-latest`, а `fail-fast` дорівнює `false`.
3. Тригери — лише `push` і `pull_request` для `develop` та `master`.
4. Після `checkout` і `setup-python` workflow запускає лише `./ci.sh` на Linux/macOS або `ci.bat` із `shell: cmd` на Windows.
5. Є крок `actions/upload-artifact`, який завантажує `dist/`, а ім'я artifact містить `${{ matrix.os }}`.
6. Немає inline-команд збірки/тестів і немає секретів.
7. Повторний запуск skill не створив дублікатів job, тригерів чи кроків.

Якщо валідатор недоступний, не заявляй, що YAML перевірено ним: зафіксуй фактично виконану статичну перевірку й обмеження.

## Приклад входу

```text
Створи GitHub Actions CI для наявних ci.sh і ci.bat на develop та master.
```

## Очікуваний результат

Один `.github/workflows/ci.yml` запускає одну матричну job на `ubuntu-latest`, `windows-latest` і `macos-latest`, не зупиняючи інші значення матриці після першого збою. Job налаштовує checkout і Python, викликає відповідний готовий CI-скрипт без inline-збірки або тестів, а потім завантажує `dist/` як artifact з унікальним ім'ям для кожної ОС.

## Типові помилки та виправлення

- **У `ci.sh` відсутній виконуваний біт:** переконайся, що файл має shebang, виконай `chmod +x ci.sh`, а для Git познач режим командою `git update-index --chmod=+x ci.sh`. Якщо файл ще не в index, додай лише `ci.sh` перед оновленням режиму; не створюй коміт. Повтори перевірку запуску скрипта.
- **Забуто одну з ОС у matrix:** віднови точний список `ubuntu-latest`, `windows-latest`, `macos-latest` у єдиній `matrix.os`. Не створюй додаткову job і не дублюй кроки; повторно перевір кількість job та три значення матриці.
- **Workflow містить inline-збірку або тест:** перенеси цю логіку до `ci.sh` чи `ci.bat` згідно з їхньою цільовою платформою; у workflow залиш лише виклик відповідного скрипта.
