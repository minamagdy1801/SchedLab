# SchedLab — CPU Scheduling Studio

SchedLab is a browser-based simulator for exploring how operating systems schedule processes on the CPU. It runs locally with no installation, build step, or server.

## Run it

1. Download or clone this repository.
2. Open `index.html` in a modern web browser.
3. Add processes, choose a scheduling policy, and select **Run simulation**.

## Features

- Seven policies: FCFS, non-preemptive SJF, SRTF, Round Robin, non-preemptive Priority, preemptive Priority, and Priority + Round Robin.
- Process input and validation for process ID, arrival time, burst time, and priority.
- Gantt timeline including idle intervals.
- Per-process Completion Time (CT), Turnaround Time (TAT), Waiting Time (WT), and Response Time (RT).
- CPU utilization, throughput, and context-switch count.
- Side-by-side comparison of all seven policies on the same workload.
- Starvation and Aging demonstration.
- Algorithm guide, built-in validation checks, and CSV export.

## Scheduling conventions

- A smaller priority number indicates a higher priority.
- Time is measured in integer units.
- Round Robin time quantum must be a positive integer.
- Priority + Round Robin selects the highest-priority ready group and rotates equal-priority processes using the selected quantum.
- Context-switch count counts changes between adjacent timeline segments.

## Project files

- `index.html` — complete application, styles, and simulator logic.
- `SchedLab-overview.svg`, `SchedLab-policies.svg`, `SchedLab-learning.svg` — project overview graphics.

## Scope

This is an educational simulator. It does not interact with the host operating system's actual process scheduler.
