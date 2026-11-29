# CPU Scheduling Visualizer

**Quantum Stealth Edition · Designed and developed by Muhammad Bilal Siddiqui (MBS)**

A Python desktop simulator for comparing three single-CPU scheduling policies on the same workload. Enter process arrival and burst times, then see the execution order on an animated Gantt chart and compare per-process and average metrics.

[Getting started](#getting-started) · [Scheduling and metrics](#scheduling-and-metrics) · [Architecture](#architecture) · [Interface gallery](#interface-gallery)

## Getting started

You’ll need Git, Python with `pip` and Tkinter, and a graphical desktop. **Python 3.13 is recommended**: Python 3.13.18 with Tk 8.6 was verified on Windows. The project does not declare a minimum Python version; other versions were not runtime-tested. On Linux, install your distribution’s Tkinter package if needed (for example, `python3-tk` on Debian or Ubuntu). `python -m tkinter` should open a small test window.

```bash
git clone https://github.com/M-Bilal-Sidd/cpu-scheduling-visualizer.git
cd cpu-scheduling-visualizer
python -m venv .venv
```

Activate the virtual environment for your shell:

| Shell | Command |
| --- | --- |
| Windows PowerShell | `.\.venv\Scripts\Activate.ps1` |
| macOS/Linux (Bash or Zsh) | `source .venv/bin/activate` |

If PowerShell blocks activation, use `.\.venv\Scripts\python.exe` instead of `python` in the next two commands. On systems where Python is named `python3`, use that command to create the environment.

```bash
python -m pip install -r requirements.txt
python cpu_scheduler.py
```

Choose **Populate with Example Processes** to load the ten-process sample. You can also add your own processes: each needs a unique ID, a non-negative integer arrival time and a positive integer burst time. Select an algorithm, enter a positive integer time quantum for Round Robin, and choose **Run Simulation**. After the chart finishes, use **Reset All** or reload the example workload to run another simulation.

## Scheduling and metrics

| Algorithm | Dispatch rule |
| --- | --- |
| First-Come, First-Served (FCFS) | Processes run to completion in arrival order. Ties are broken by process ID in lexicographic order. |
| Shortest Job First (SJF, non-preemptive) | At each dispatch, choose the shortest burst among processes that have already arrived, then run it to completion. Ties are broken by arrival time, then process ID. |
| Round Robin (RR) | A FIFO ready queue gives each process up to one quantum per turn. New arrivals through the end of a slice join the queue before the unfinished process is put back at the tail. Simultaneous arrivals are ordered by process ID. |

An empty ready queue advances the simulated clock to the next arrival. The space between execution blocks represents idle time.

| Metric | Meaning |
| --- | --- |
| Completion Time (CT) | The simulated clock time at which the process finishes its final execution slice. |
| Turnaround Time (TAT) | `CT − arrival time`: total time from arrival to completion. |
| Waiting Time (WT) | `TAT − burst time`: total time spent waiting during the process’s lifetime, including between RR slices. |

The summary cards show the arithmetic mean of waiting and turnaround times across all processes. All values are in simulated time units.

## Architecture

```mermaid
flowchart LR
    Input["Process form or example workload"] --> UI["App: input validation and controls"]
    UI --> Scheduler["CPUScheduler: FCFS, SJF or RR"]
    Scheduler --> Timeline["GanttCanvas: execution timeline"]
    Scheduler --> Metrics["App: per-process metrics and averages"]
```

[`cpu_scheduler.py`](cpu_scheduler.py) contains the entry point and three main classes. `App` manages the CustomTkinter interface and validates input. `CPUScheduler.run()` computes execution blocks and metrics synchronously without drawing widgets. `GanttCanvas`, a Tkinter canvas, animates the resulting blocks. [`requirements.txt`](requirements.txt) lists CustomTkinter as the application dependency.

## Interface gallery

Captures from the repository show the three scheduling views and the original Quantum Stealth splash artwork. The current entry point opens the main application window directly.

| FCFS · arrival order | SJF · shortest ready job |
| --- | --- |
| [![FCFS timeline and per-process results](FCFS.png)](FCFS.png) | [![Non-preemptive SJF timeline and summary cards](SJF.png)](SJF.png) |

| Round Robin · time slices | Quantum Stealth · original splash artwork |
| --- | --- |
| [![Round Robin timeline with multiple time slices](round%20robin.png)](round%20robin.png) | [![Quantum Stealth splash artwork](Starting%20Page.png)](Starting%20Page.png) |

## Known limitations

- The model uses one CPU, one CPU burst per process and integer time units. It does not model I/O, context-switch overhead or a real operating system scheduler.
- Workloads are held in memory. Very long bursts or small Round Robin quanta can make the interface slow and the chart harder to read.
- **Run Simulation** may stay disabled after the animation completes. **Reset All** or **Populate with Example Processes** restores it and replaces the current workload.
- The dependency list is unpinned, and there is no checked-in automated test suite or packaged desktop release.

---

**Muhammad Bilal Siddiqui (MBS)** · [GitHub](https://github.com/M-Bilal-Sidd) · [LinkedIn](https://www.linkedin.com/in/muhammad-bilal-siddiqui-mbs/)
