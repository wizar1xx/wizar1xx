<div align="center">

```text
\$ whoami
Stepan (@wizar1xx) — Backend & Systems Engineer
```

**Проектирую асинхронные веб-сервисы, отказоустойчивые очереди задач и системы мониторинга.**

[![Python](https://shields.io)](https://github.com)
[![FastAPI](https://shields.io)](https://github.com)
[![SQLite](https://shields.io)](https://github.com)
[![C++](https://shields.io)](https://github.com)

</div>

---

### `// Featured Engineering Projects`

<table>
  <tr>
    <th align="left">Проект</th>
    <th align="left">Архитектура и решаемая задача</th>
    <th align="left">Стек</th>
  </tr>
  <tr>
    <td><b><a href="/wizar1xx/chronos-net">ChronosNet</a></b></td>
    <td>
      Распределенный брокер фоновых задач (Producer/Consumer).<br>
      • Атомарный захват задач (защита от <i>race condition</i>)<br>
      • Экспоненциальный повтор при сбоях (<i>Exponential Backoff</i>)<br>
      • Карантин (<i>Dead Letter Queue</i>) и веб-панель управления
    </td>
    <td><code>FastAPI</code><br><code>aiosqlite</code><br><code>Asyncio</code></td>
  </tr>
  <tr>
    <td><b><a href="/wizar1xx/pulse-guard">PulseGuard</a></b></td>
    <td>
      Асинхронный микросервис для мониторинга Uptime и Latency.<br>
      • Параллельный опрос эндпоинтов без блокировки потока<br>
      • Неблокирующая запись метрик в SQLite<br>
      • Живой веб-дашборд с отрисовкой графиков на Canvas
    </td>
    <td><code>FastAPI</code><br><code>HTTPX</code><br><code>SQLite</code><br><code>Canvas JS</code></td>
  </tr>
  <tr>
    <td><b><a href="/wizar1xx/log-sentinel-">LogSentinel</a></b></td>
    <td>
      Потоковый анализатор веб-логов и детектор аномалий трафика.<br>
      • Чтение файлов через генераторы (<i>O(1)</i> по памяти)<br>
      • Детекция Bruteforce и HTTP Flood методом скользящего окна<br>
      • Генерация JSON-отчетов и синтетического трафика
    </td>
    <td><code>Python</code><br><code>Regex</code><br><code>Deque</code><br><code>CLI</code></td>
  </tr>
</table>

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
