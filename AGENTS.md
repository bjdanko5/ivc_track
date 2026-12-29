# AGENTS.md — ivc_track

Общие правила, операционные правила, флоу-триггер и palace-контракт — в глобальном
слое (репо bjdanko5/agent-rule → ~/.pi/agent/AGENTS.md). Здесь — только специфика
проекта. Не дублировать общее.

## Проект (ivc_track)
- Streamlit-приложение (Python 3.12, streamlit 1.40): отслеживание квитанций
  через SOAP-сервис + интеграция с ЮKassa.
- Точки входа: `main.py`, `pages/`, `update_payments.py`; общее: `common_soap.py`,
  `yookassa_common.py`.
- Управление сервисом: `restart_ivc_track.sh`, `Manage_ivc_track.sh` —
  рестарт/деплой только по явной команде.
- Зависимости: `requirements.in` → `requirements.txt`; venv в `venv/`.
- Git: `github.com/bjdanko5/ivc_track`, ветка `main`; коммитить только свои файлы.

### Память — параметры проекта
- wing: `ivc_track` (создаётся первой записью); комнаты: diary, general.
