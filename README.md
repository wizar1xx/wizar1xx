<div align="center">
  <img src="https://demolab.com" alt="Typing SVG" />
</div>

---

### `01 // FEATURED SYSTEMS & ARCHITECTURE`

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>⚡ <a href="https://github.com">ChronosNet — Task Broker</a></h3>
      <p><b>Распределенный брокер фоновых задач и воркеров</b></p>
      <ul>
        <li><b>Zero Race Conditions:</b> атомарный захват задач через транзакции <code>BEGIN IMMEDIATE</code></li>
        <li><b>Self-Healing:</b> экспоненциальный повтор при сбоях (<i>Exponential Backoff</i>)</li>
        <li><b>Dead Letter Queue:</b> карантин упавших задач и ручной ретрай из веб-консоли</li>
      </ul>
      <p><code>Python 3.10+</code> <code>FastAPI</code> <code>aiosqlite</code> <code>Asyncio</code></p>
    </td>
    <td width="50%" valign="top">
      <h3>📡 <a href="https://github.com">PulseGuard — Uptime Monitor</a></h3>
      <p><b>Асинхронный микросервис мониторинга API и задержек</b></p>
      <ul>
        <li><b>Concurrent Polling:</b> параллельный опрос эндпоинтов без блокировки потока</li>
        <li><b>Non-Blocking I/O:</b> асинхронная запись метрик в SQLite</li>
        <li><b>Live Telemetry:</b> дашборд с отрисовкой графиков задержки на HTML5 Canvas</li>
      </ul>
      <p><code>Python 3.10+</code> <code>FastAPI</code> <code>HTTPX</code> <code>Canvas JS</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🛡️ <a href="https://github.com">LogSentinel — Security Analyzer</a></h3>
      <p><b>Потоковый парсер логов и детектор сетевых аномалий</b></p>
      <ul>
        <li><b>O(1) Memory Footprint:</b> чтение гигабайтных логов через генераторы без загрузки в RAM</li>
        <li><b>Threat Detection:</b> поиск Bruteforce и HTTP Flood методом скользящего окна (<code>deque</code>)</li>
        <li><b>Autonomous Benchmark:</b> встроенный генератор синтетического трафика и атак</li>
      </ul>
      <p><code>Python</code> <code>Regex</code> <code>Sliding Window</code> <code>CLI</code></p>
    </td>
    <td width="50%" valign="top">
      <h3>🚀 <a href="https://github.com">Rocket-Landing — Flight Control</a></h3>
      <p><b>Инженерная симуляция автоматической посадки ступени</b></p>
      <ul>
        <li><b>Control Theory:</b> моделирование динамики спуска и стабилизации в реальном времени</li>
        <li><b>Physics Mechanics:</b> расчет вектора тяги, гравитации и компенсации отклонений</li>
        <li><b>Engineering R&D:</b> прикладной проект на стыке физики и программирования</li>
      </ul>
      <p><code>Physics</code> <code>Simulation</code> <code>Control Systems</code> <code>Web</code></p>
    </td>
  </tr>
</table>

---

### `02 // PRODUCTION STACK & TELEMETRY`

```toml
[core]
languages   = ["Python 3.10+", "SQL", "C++", "JavaScript (ES6+)", "Lua"]
paradigms   = ["Asynchronous Programming", "Producer/Consumer", "Event-Driven", "OOP"]

[backend]
frameworks  = ["FastAPI", "Uvicorn", "Pydantic"]
networking  = ["asyncio", "httpx", "aiohttp", "REST API"]
databases   = ["SQLite (aiosqlite)", "ACID Transactions", "Query Indexing"]

[tooling]
devops      = ["Git", "GitHub Actions (CI/CD)", "VS Code", "PowerShell / Bash"]
```

<div align="center">
  <img src="https://vercel.app" alt="GitHub Stats" />
  <img src="https://vercel.app" alt="Top Languages" />
</div>
