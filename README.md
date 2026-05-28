# backup

Утилита для создания бэкапов файлов.

## Содержание

- [Быстрый старт](#быстрый-старт)
- [Установка](#установка)
- [Использование](#использование)
- [Разработка](#разработка)
- [Лицензия](#лицензия)

## Быстрый старт

```bash
git clone git@github.com:example/backup.git
cd backup
python -m backup --help
```

## Установка

Зависимости: Python 3.11+. Виртуальное окружение по желанию.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Использование

Простейший сценарий:

```bash
python -m backup file1

# Обработка файла: file1
# Создана директория: _BACKUP
# Успешно: file1 -> _BACKUP/file1-20250714-lastmodified
```

<details>
<summary>Расширенный сценарий</summary>

```bash
python -m backup file1 file2 dir1/ dir2/
```

</details>

## Разработка

- Запуск тестов: `pytest`
- Стиль: `ruff check .`
- Перед PR — см. [CONTRIBUTING.md](CONTRIBUTING.md).

## Лицензия

MIT — см. [LICENSE](LICENSE).

## TODO

- [ ] Добавить автоматическое сжатие файлов/директорий
