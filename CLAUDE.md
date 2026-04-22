# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the Project

```bash
python SimulacaoMercadoFinanceiro_v3.py
```

No external dependencies — only Python standard library. The `.venv/` virtual environment exists but is not required.

## Project Overview

**Financial Market Simulation** — an educational simulator for an INATEL Operating Systems course. It teaches CPU scheduling algorithms (Chapter 5) and synchronization/race conditions (Chapter 6) by mapping OS concepts onto a stock market metaphor:

- **Processes** = financial news items with a `burst_time` (number of affected stocks × 2-3) and an `arrival_time`
- **CPU** = the scheduler executing news processes that update stock prices
- **Shared resources** = stock prices protected (or intentionally unprotected) by mutex locks

## Architecture

The entire project is a single file: `SimulacaoMercadoFinanceiro_v3.py` (~1364 lines).

### Global State — `class G`

All shared simulation state lives in class `G` as class variables. Mutexes protect concurrent access:
- `mutex_fila` — ready queue
- `mutex_mkt` — stock prices (the race condition demonstration section)
- `mutex_cpu`, `mutex_hist`, `mutex_res`, `mutex_tsim`, `mutex_thr`

`G.modo_sync` (bool) controls whether `mutex_mkt` is used. When `False`, race conditions occur intentionally, tracked in `G.races`.

### Process Model — `class Processo`

Each news item is a process with PID, `burst_time`, `t_chegada_sim` (arrival in simulated units), affected tickers, and price impacts. Categorized as "curto"/"medio"/"longo" by burst time.

### Daemon Loops (background threads)

| Thread | Interval | Role |
|--------|----------|------|
| `loop_gerador()` | `taxa_chegada` (1–15s) | Spawns new `Processo` objects into the ready queue |
| `loop_escalonador()` | 0.2s poll | Runs FCFS/SJF/RR algorithm; dispatches `ThreadExecutora` per process |
| `loop_ruido()` | 0.5–1.5s | Adds background price noise independent of news |
| `loop_candles()` | 3s | Closes current OHLC candle and opens a new one |

### Scheduling Algorithms

Implemented inside `loop_escalonador()` via the `algoritmo` selector:
- **FCFS** — non-preemptive, arrival order
- **SJF** — non-preemptive, shortest `burst_time` first
- **RR** — preemptive with configurable quantum; measures real elapsed time and converts to simulated units

Gantt chart data (arrival, burst, wait times) is accumulated in `G.resultados` and rendered by three `GanttWidget` instances.

### Synchronization Demo — `class ThreadExecutora`

Each scheduled process runs in a `ThreadExecutora` thread that updates stock prices. Two modes:
- `_com_mutex()` — acquires `G.mutex_mkt` before writing (safe)
- `_sem_mutex()` — writes without locking (intentional race condition)

Thread lifecycle states shown in the UI log: DISPUTANDO → EXECUTANDO → CALCULANDO → LIBERANDO (or RACE on conflict).

### UI Layout (Tkinter)

- **Header**: PID counter, thread count, simulated time, sync mode badge
- **Controls bar**: Sliders for `taxa_chegada`, queue limit, volatility, RR quantum; algorithm radio buttons; Start/Pause/Reset/Sync-toggle buttons
- **Central panel**: Candlestick chart (switchable ticker), ready queue visualization, three Gantt chart widgets
- **Right tabs**: Scheduler log (Cap 5) and thread sync log (Cap 6)
- **Wallet panel**: Live OHLC ticker strip for 10 Brazilian stocks (VALE3, PETR4, ITUB4, …)
- **Footer**: Queue RAM bar, execution counters

DPI scaling is computed at startup (`SCALE` factor) from screen resolution.

## Key Conventions

- **Simulated time** (`t_sim`) is discrete integer units; real wall-clock time drives animation via `time.sleep()`.
- Color scheme: green/yellow/red for process length; dark navy/black background throughout.
- Wait time formula displayed in Gantt: `tempo_espera_sim = t_inicio - t_chegada`.
