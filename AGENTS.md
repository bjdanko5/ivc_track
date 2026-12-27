# AGENTS.md — ivc_track

**ПЕРВОЕ ДЕЙСТВИЕ В СЕССИИ:** выполни блок `Warm-start` ниже, прежде чем отвечать
на любой запрос.

## Общие правила — зеркало (источник истины: palace `agent/rules`)

Общие правила (стиль, tool priority, UTF-8, codemode, анти-цикл) загружаются из
palace через warm-start. Fallback при недоступности palace: отвечать кратко, на
русском; поиск кода → asgrep первым, типы/диагностика → LSP; явный
`encoding='utf-8'`; первая строка codemode — `// @options`, независимые вызовы
батчить (`Promise.allSettled`); коммитить только свои файлы.

## Warm-start (молча, один codemode-блок)
```javascript
// @options: {"max_output_tokens": 600}
const settled = await Promise.allSettled([
  tools.mcp__mempalace__palace_query({
    command: 'FIND "agent rules style tool priority encoding" IN agent/rules LIMIT 5'
  }),
  tools.mcp__mempalace__palace_query({
    command: 'KG agent'
  })
]);
const [rulesR, kgR] = settled;
if (rulesR.status === 'rejected' && kgR.status === 'rejected') {
  return {
    warmStart: 'FAILED',
    note: 'palace недоступен (217/ssh/MCP) — действуй по fallback-разделам этого AGENTS.md («Память», правила проекта); после починки palace повтори warm-start',
    errors: [String(rulesR.reason).slice(0, 150), String(kgR.reason).slice(0, 150)]
  };
}
const parse = r => (r?.content?.[0]?.text ? JSON.parse(r.content[0].text) : {});
const hits = rulesR.status === 'fulfilled' ? (parse(rulesR.value).results ?? []) : [];
const facts = kgR.status === 'fulfilled' ? (parse(kgR.value).facts ?? []) : [];
return {
  warmStart: (rulesR.status === 'fulfilled' && kgR.status === 'fulfilled') ? 'OK' : 'PARTIAL',
  rules: hits.map(h => h.text),
  facts: facts.map(f => `${f.predicate} -> ${f.object}`)
};
```

## Проект (ivc_track)

- Streamlit-приложение (Python 3.12, streamlit 1.40): отслеживание квитанций
  через SOAP-сервис + интеграция с ЮKassa.
- Точки входа: `main.py`, `pages/`, `update_payments.py`; общее: `common_soap.py`,
  `yookassa_common.py`.
- Управление сервисом: `restart_ivc_track.sh`, `Manage_ivc_track.sh` —
  рестарт/деплой только по явной команде.
- Зависимости: `requirements.in` → `requirements.txt`; venv в `venv/`.
- Git: репозиторий `github.com/bjdanko5/ivc_track`, ветка `main`;
  коммитить только свои файлы.

### Флоу агентов
По триггеру «Дальше флоу» / «Старт флоу» / «Флоу <N>» — прочитать
`docs/agent_flows.md` и следовать ему (Флоу 0 планирование / Флоу 1 исполнение).
Без триггера документ не читать.

### Память — MemPalace MCP (light-режим, сервер 192.168.10.217)

- wing: `ivc_track` (создаётся первой записью); `agent_name: "pi"`; комнаты: diary, general.
- Запросы: `palace_query({ command: 'FIND "<запрос>" IN ivc_track LIMIT 5' })`,
  `KG <сущность>`, `diary_read`.
- Запись: `palace_exec({ action: 'diary_write', agent_name: 'pi', topic: '<латиница>',
  entry: '<текст>' })`; граф — `kg_add` идемпотентен (subject/predicate/object
  ≤128 символов). НЕ `diary_search`.
- Итоги сессий — в дневник (room `diary`).