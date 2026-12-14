```text
╔══════════════════════════════════════════════════════════════════════════════╗
║  wizar1xx@production:~$ ./system_info.sh --all                               ║
║                                                                              ║
║             _                _                                               ║
║  __      __(_)______ _ _ __ / |_  ____  __                                   ║
║  \ \ /\ / /| |_  / _` | '__|| \ \/ /\ \/ /                                   ║
║   \ V  V / | |/ / (_| | |   | |>  <  >  <                                    ║
║    \_/\_/  |_/___\__,_|_|   |_/_/\_\/_/\_\                                   ║
║                                                                              ║
║  :: ROLE       Backend & Systems Software Engineer                           ║
║  :: CORE       Python 3.10+ • FastAPI • Asyncio • SQLite • C++ • JavaScript  ║
║  :: DOMAINS    Distributed Task Queues • Telemetry & APM • Control Systems   ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

### `01 // PRODUCTION & ENGINEERING PORTFOLIO`

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>⚡ <a href="https://github.com/wizar1xx/chronos-net">ChronosNet</a> <code>v1.0</code></h3>
      <p><b>Distributed Task Queue & Background Worker Broker</b></p>
      <p>Отказоустойчивый брокер фоновых задач с пулом асинхронных воркеров и веб-консолью управления.</p>
      <ul>
        <li><b>Zero Race Conditions:</b> атомарный захват задач через транзакции <code>BEGIN IMMEDIATE</code></li>
        <li><b>Self-Healing:</b> экспоненциальный повтор при сбоях (<i>Exponential Backoff</i> ^n$)</li>
        <li><b>Dead Letter Queue:</b> карантин упавших задач и ручной перезапуск из UI</li>
      </ul>
      <details>
        <summary><code>[ Architecture Pipeline ]</code></summary>
        <pre>API (Producer) ──▶ SQLite WAL (Queue) ──▶ Async Workers (x3)
                                                │
                         DLQ (DEAD) ◀── [Fail] ─┴─ [OK] ──▶ COMPLETED</pre>
      </details>
      <br>
      <p><b>Stack:</b> <code>Python 3.10+</code> • <code>FastAPI</code> • <code>aiosqlite</code> • <code>Asyncio</code></p>
    </td>
    <td width="50%" valign="top">
      <h3>📡 <a href="https://github.com/wizar1xx/pulse-guard">PulseGuard</a> <code>v1.0</code></h3>
      <p><b>Async Uptime & Latency Monitoring Microservice</b></p>
      <p>Микросервис параллельного опроса эндпоинтов с записью телеметрии и живым дашбордом.</p>
      <ul>
        <li><b>Concurrent Polling:</b> неблокирующий опрос API через <code>httpx.AsyncClient</code></li>
        <li><b>Time-Series Storage:</b> асинхронная запись метрик и статусов в SQLite</li>
        <li><b>Live Telemetry UI:</b> отрисовка графиков задержки (sparklines) на HTML5 Canvas</li>
      </ul>
      <details>
        <summary><code>[ Architecture Pipeline ]</code></summary>
        <pre>Background Poller ──▶ httpx.gather() ──▶ Target APIs (200/503)
        │
        ▼
  SQLite Metrics ──▶ FastAPI REST ──▶ HTML5 Canvas Dashboard</pre>
      </details>
      <br>
      <p><b>Stack:</b> <code>Python 3.10+</code> • <code>FastAPI</code> • <code>HTTPX</code> • <code>Canvas JS</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🛡️ <a href="https://github.com/wizar1xx/log-sentinel-">LogSentinel</a> <code>CLI</code></h3>
      <p><b>Streaming Web-Log Analyzer & Anomaly Detector</b></p>
      <p>Высокопроизводительный анализатор логов Nginx/Apache для выявления сетевых атак.</p>
      <ul>
        <li><b>O(1) Memory Footprint:</b> потоковое чтение через генераторы без загрузки в RAM</li>
        <li><b>Threat Detection:</b> поиск Bruteforce и HTTP Flood методом скользящего окна (<code>deque</code>)</li>
        <li><b>Benchmark Suite:</b> встроенный генератор синтетического трафика и экспорт в JSON</li>
      </ul>
      <details>
        <summary><code>[ Detection Engine ]</code></summary>
        <pre>access.log (Stream) ──▶ Regex Parser ──▶ Sliding Window (deque)
                                                │
                       JSON Report ◀── [Bruteforce / Flood / Probing]</pre>
      </details>
      <br>
      <p><b>Stack:</b> <code>Python</code> • <code>Regex</code> • <code>Sliding Window</code> • <code>CLI</code></p>
    </td>
    <td width="50%" valign="top">
      <h3>🚀 <a href="https://github.com/wizar1xx/Rocket-landing">Rocket-Landing</a> <code>R&D</code></h3>
      <p><b>Autonomous Reusable Stage Landing Simulation</b></p>
      <p>Инженерная симуляция автоматической посадки и стабилизации возвращаемой ступени.</p>
      <ul>
        <li><b>Control Theory:</b> моделирование динамики спуска и стабилизации в реальном времени</li>
        <li><b>Physics Mechanics:</b> расчет вектора тяги, гравитации и компенсации отклонений</li>
        <li><b>Applied Math:</b> численное интегрирование уравнений движения</li>
      </ul>
      <details>
        <summary><code>[ Control Loop ]</code></summary>
        <pre>Telemetry (Alt/Vel/Angle) ──▶ PID / Guidance Controller
         ▲                               │
         └────── Physics Engine ◀── Thrust & Gimbal Vector</pre>
      </details>
      <br>
      <p><b>Stack:</b> <code>Physics</code> • <code>Control Systems</code> • <code>JavaScript</code> • <code>HTML5</code></p>
    </td>
  </tr>
</table>

---

### `02 // ARCHITECTURE & ENGINEERING PRINCIPLES`

<details open>
<summary><b>Развернуть конфигурацию стека (stack.toml)</b></summary>
<br>

```toml
[languages]
primary   = ["Python 3.10+", "SQL", "C++"]
frontend  = ["JavaScript (ES6+)", "HTML5 Canvas", "CSS3"]
scripting = ["Lua", "PowerShell", "Bash"]

[backend_architecture]
frameworks  = ["FastAPI", "Uvicorn", "Pydantic"]
async_stack = ["asyncio", "httpx", "aiohttp", "aiosqlite"]
patterns    = ["Producer/Consumer", "Dead Letter Queue", "Exponential Backoff", "Log Streaming"]

[infrastructure]
databases   = ["SQLite", "ACID Transactions", "Query Indexing"]
tools       = ["Git", "GitHub", "VS Code", "REST API"]
```

</details>

---

<div align="center">
  <code>[ STATUS: READY FOR BACKEND / PYTHON ENGINEERING CHALLENGES ]</code>
</div>

