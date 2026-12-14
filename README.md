```text
             _                _              
  __      __(_)______ _ _ __ / |_  ____  __  
  \ \ /\ / /| |_  / _` | '__|| \ \/ /\ \/ /  
   \ V  V / | |/ / (_| | |   | |>  <  >  <   
    \_/\_/  |_/___\__,_|_|   |_/_/\_\/_/\_\  
                                             
  > Stepan (@wizar1xx) :: Backend & Systems Developer
  > Focus: High-Throughput Async Services, Distributed Queues & Telemetry
```

---

### `01 // PRODUCTION & PORTFOLIO PROJECTS`

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>⚡ <a href="https://github.com">ChronosNet</a></h3>
      <p><i>Distributed Task Queue & Background Worker Broker</i></p>
      <ul>
        <li><b>Zero Race Conditions:</b> атомарный захват задач через транзакции <code>BEGIN IMMEDIATE</code></li>
        <li><b>Fault Tolerance:</b> экспоненциальный повтор при сбоях (<i>Exponential Backoff</i>)</li>
        <li><b>Dead Letter Queue:</b> изоляция упавших задач и ручной ретрай через UI</li>
      </ul>
      <p><code>Python</code> <code>FastAPI</code> <code>aiosqlite</code> <code>Asyncio</code></p>
    </td>
    <td width="50%" valign="top">
      <h3>📡 <a href="https://github.com">PulseGuard</a></h3>
      <p><i>Async Uptime & Latency Monitoring Microservice</i></p>
      <ul>
        <li><b>Concurrent Polling:</b> параллельный опрос API через <code>httpx.AsyncClient</code></li>
        <li><b>Non-blocking Storage:</b> асинхронная запись телеметрии в SQLite</li>
        <li><b>Live Telemetry UI:</b> дашборд с отрисовкой графиков задержки на HTML5 Canvas</li>
      </ul>
      <p><code>Python</code> <code>FastAPI</code> <code>HTTPX</code> <code>Canvas JS</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🛡️ <a href="https://github.com">LogSentinel</a></h3>
      <p><i>Streaming Web-Log Analyzer & Anomaly Detector</i></p>
      <ul>
        <li><b>O(1) Memory Footprint:</b> потоковый парсинг гигабайтных логов через генераторы</li>
        <li><b>Threat Detection:</b> поиск Bruteforce и HTTP Flood методом скользящего окна (<code>deque</code>)</li>
        <li><b>CLI & Reporting:</b> встроенный генератор атак и экспорт отчетов в JSON</li>
      </ul>
      <p><code>Python</code> <code>Regex</code> <code>Algorithms</code> <code>CLI</code></p>
    </td>
    <td width="50%" valign="top">
      <h3>🚀 <a href="https://github.com">Rocket-Landing</a></h3>
      <p><i>Autonomous Reusable Stage Landing Simulation</i></p>
      <ul>
        <li><b>Control Theory:</b> моделирование динамики спуска и стабилизации ступени</li>
        <li><b>Physics Engine:</b> расчет траектории, тяги и компенсации отклонений</li>
        <li><b>Engineering:</b> прикладной проект на стыке механики и программирования</li>
      </ul>
      <p><code>Physics</code> <code>Simulation</code> <code>Control Systems</code></p>
    </td>
  </tr>
</table>

---

### `02 // SYSTEM ARCHITECTURE & TECH STACK`

```toml
[languages]
primary   = ["Python 3.10+", "SQL", "C++"]
scripting = ["JavaScript (ES6+)", "Lua", "PowerShell / Bash"]

[backend_and_async]
frameworks = ["FastAPI", "Uvicorn", "Pydantic"]
networking = ["asyncio", "httpx", "aiohttp", "REST API"]
databases  = ["SQLite (aiosqlite)", "Relational Schema Design", "ACID Transactions"]

[tools_and_workflow]
environment = ["Git", "GitHub", "VS Code", "Linux / Windows"]
```

---

<div align="center">

**Открыт к стажировкам и позициям Junior / Junior+ Backend Python Developer**

</div>
