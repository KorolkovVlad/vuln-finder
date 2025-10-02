# Vuln Finder

Автоматический инструмент для поиска потенциальных уязвимостей в бинарных файлах.

## Возможности (MVP)
- Декомпиляция бинарников (r2, Ghidra headless)
- Экспорт псевдокода и функций в JSON
- Статический анализ (YARA-правила, taint-анализ)
- Динамическая валидация (angr)
- Генерация отчетов (HTML + JSON)

## Структура репозитория
```
project-root/
├── docker/               # Dockerfile и окружение
├── src/                  # Исходный код проекта
├── tests/                # Тесты (pytest)
├── requirements.txt      # Python-зависимости
├── pyproject.toml        # Метаданные проекта
├── .github/workflows     # CI-конфигурация
└── README.md             # Этот файл
```

## Запуск проекта

### 1. Сборка Docker-образа
```bash
docker build -t vuln-finder ./docker
```

### 2. Запуск анализа
```bash
docker run --rm -v $(pwd):/app vuln-finder
```

По умолчанию запускается заглушка `src/__init__.py`. В дальнейшем будет заменена на полноценный CLI.

### 3. Запуск тестов
```bash
docker run --rm vuln-finder pytest tests
```

## CI
- GitHub Actions собирает образ и запускает тесты при каждом push/pull request.

---

✍️ Автор: (укажи себя)
