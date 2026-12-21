# Changelog

## [0.1.0] - 2026-12-21
### Added
- Базовый сервер на Express (`src/index.js`) и маршрут `/health` с `uptime`.
- Файл `.env.example`, описание запуска, структуры и использования в `README.md`.
- Скрипт проверки `tools/check.py` и `requirements.txt`.
- Раздел об авторе, добавленный через Pull Request #1.

### Fixed
- Разрешён конфликт конфигурации порта (оставлен `process.env.PORT || 4000`).
