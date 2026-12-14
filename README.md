<div align="center">

```bash
\$ whoami
Stepan (@wizar1xx) — Backend & Systems Engineer
```

**Проектирую асинхронные веб-сервисы, отказоустойчивые очереди задач и системы мониторинга.**

`Python 3.10+` • `FastAPI` • `Asyncio` • `SQLite` • `C++` • `REST API`

</div>

---

### `// Featured Engineering Projects`

| Проект | Архитектура и решаемая задача | Стек |
| :--- | :--- | :--- |
| **[ChronosNet](https://github.com)** | Распределенный брокер фоновых задач (Producer/Consumer).<br>• Атомарный захват задач (защита от *race condition*)<br>• Экспоненциальный повтор при сбоях (*Exponential Backoff*)<br>• Карантин (*Dead Letter Queue*) и веб-панель управления | `FastAPI`<br>`aiosqlite`<br>`Asyncio` |
| **[PulseGuard](https://github.com)** | Асинхронный микросервис для мониторинга Uptime и Latency.<br>• Параллельный опрос эндпоинтов без блокировки потока<br>• Неблокирующая запись метрик в SQLite<br>• Живой веб-дашборд с отрисовкой графиков на Canvas | `FastAPI`<br>`HTTPX`<br>`SQLite`<br>`Canvas JS` |
| **[LogSentinel](https://github.com)** | Потоковый анализатор веб-логов и детектор аномалий трафика.<br>• Чтение файлов через генераторы (*O(1)* по памяти)<br>• Детекция Bruteforce и HTTP Flood методом скользящего окна<br>• Генерация JSON-отчетов и синтетического трафика | `Python`<br>`Regex`<br>`Deque`<br>`CLI` |

---

### `// Core Stack & Focus`

```yaml
backend:
  languages: [Python 3.10+, SQL, C++, JavaScript (ES6+)]
  frameworks: [FastAPI, Uvicorn, Pydantic]
  async_io: [asyncio, httpx, aiosqlite]
concepts:
  - Distributed Queues & Background Workers
  - High-Throughput Log Streaming & Security Auditing
  - RESTful API Design & Real-time Telemetry
```
