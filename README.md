# Operating Systems — Assignments & Projects

![Language](https://img.shields.io/badge/Language-C++-00599C?style=flat-square&logo=cplusplus)
![Course](https://img.shields.io/badge/Course-Operating%20Systems-2ea44f?style=flat-square)
![Status](https://img.shields.io/badge/Status-In%20Progress-blue?style=flat-square)

## Overview

This repository contains my coursework, lab assignments, and practical implementations for the **Operating Systems** course at the **Information Technology Department, Faculty of Industrial and Energy Technology — Borg Al Arab Technological University**.

The goal of this repository is to document and organize clean, working implementations of core OS concepts—starting with CPU scheduling algorithms and expanding as new topics are covered throughout the semester.

---

## Repository Structure

```text
Operating-Systems/
├── 01-FCFS-CPU-Scheduling/
│   ├── fcfs.cpp
│   └── README.md (optional)
├── 02-Upcoming-Assignments/
└── README.md
```

---

## Assignments & Projects Index

| # | Topic | Language | Status | Description |
| :-: | :--- | :-: | :-: | :--- |
| **01** | **FCFS CPU Scheduling** | C++ | Completed | Non-preemptive First-Come, First-Served scheduler with Gantt chart & idle time handling. |
| **02** | *More assignments coming soon...* | — | Planned | Future labs and projects will be added here. |

---

## Featured Implementation: 01 — FCFS CPU Scheduling

### Description
A C++ console application that simulates the **First-Come, First-Served (FCFS)** CPU scheduling algorithm. Processes are executed in the exact order of their arrival, and once a process acquires the CPU, it runs until completion (non-preemptive).

### Key Features
* **Input Validation:** Rejects non-integer values, negative arrival times ($AT < 0$), and non-positive burst times ($BT \le 0$).
* **Arrival-Order Sorting:** Automatically sorts processes by Arrival Time while preserving the original input order for ties.
* **Idle Time Handling:** Detects and displays CPU idle gaps when no process is ready in the queue.
* **Scheduling Metrics:** Calculates Start Time ($ST$), Completion Time ($CT$), Turnaround Time ($TAT$), Waiting Time ($WT$), and Response Time ($RT$) for every process, along with overall averages.
* **Text-Based Gantt Chart:** Visualizes process execution intervals and idle periods directly in the terminal.

### Formulas Used
* $CT = ST + BT$
* $TAT = CT - AT$
* $WT = TAT - BT$
* $RT = ST - AT$

### How to Compile & Run

Make sure you have a C++ compiler (such as `g++`) installed, then run:

```bash
# Clone the repository
git clone https://github.com/<moamentorky8>/<Operating Systems — Assignments & Projects>.git

# Navigate to the assignment directory
cd <Operating Systems — Assignments & Projects>/01-FCFS-CPU-Scheduling

# Compile the source code
g++ fcfs.cpp -o fcfs

# Run the executable
./fcfs
```

*(On Windows, run `fcfs.exe` instead of `./fcfs`.)*

---

## Author

* **Name:** Moamen Abdelfattah Hassun Mohamed
* studentID:2520722
* **University:** Borg Al Arab Technological University (BATU)
* **Department:** Information Technology
* **GitHub:** [@moamentorky8](https://github.com/moamentorky8)

---

*This repository is maintained for educational purposes as part of undergraduate Operating Systems coursework.*
