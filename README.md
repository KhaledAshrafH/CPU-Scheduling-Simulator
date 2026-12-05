<div align="center">

<img src="assets/CPU-Scheduling-Simulator-cover-modified.png" alt="CPU Scheduling Simulator cover" width="100%" />

# CPU Scheduling Simulator

**Java Swing simulator for four CPU schedulers: non-preemptive Priority and SJF, SRTF and the adaptive-quantum AGAT round robin, with a JFreeChart timeline.**

<p>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/Java_Swing-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java Swing" />
  <img src="https://img.shields.io/badge/JFreeChart-C0392B?style=for-the-badge" alt="JFreeChart" />
</p>

<a href="https://khaledashraf.vercel.app/en/projects/cpu-scheduling-simulator"><b>Portfolio</b></a> &nbsp;•&nbsp; <a href="https://github.com/KhaledAshrafH/CPU-Scheduling-Simulator/issues"><b>Report an Issue</b></a>

</div>

---

## 📖 About

**CPU Scheduling Simulator** shows how an operating system picks the next process to run. You add processes (name, arrival time, burst time, priority, quantum), choose a scheduler and press **Run**. Two windows open: a colour-coded **CPU Usage** Gantt chart (JFreeChart) and a text log with the execution order, each process's **waiting** and **turnaround** time and their averages.

<p align="center">
  <img src="assets/main-window__.png" alt="Main window: process list on the left, scheduler choice, Age and Context Switching on the right" width="700" />
</p>

## ✨ Features

| Scheduler | Type | Uses Context Switching | Uses Age (aging) |
|---|---|:-:|:-:|
| **Priority Scheduling** | Non-preemptive, lower number = higher priority | ✅ | ✅ |
| **Shortest Job First** | Non-preemptive | ❌ | ✅ |
| **Shortest-Remaining Time First** | Preemptive, checked every time unit | ✅ | ✅ |
| **AGAT** | Round robin with a quantum per process and preemption by AGAT factor | ❌ | ❌ |

- **Aging:** in Priority, SJF and SRTF, a ready process that has waited at least *Age* time units (default 32) is picked next, whatever its priority or burst.
- **Context switching** (default 1) adds idle time between two processes. In SRTF it is added after the schedule is built, by shifting the later segments.
- The **Quantum** column is only used by AGAT.

## 🧠 AGAT Scheduling

AGAT is a round robin variant where **each process has its own quantum**, and the process with the **lowest AGAT factor** can take the CPU:

```text
AGAT factor = (10 − priority) + ⌈arrival / V1⌉ + ⌈remaining burst / V2⌉
V1 = last arrival time / 10, or 1 if the last arrival time ≤ 10
V2 = largest remaining burst in the ready queue / 10, or 1 if it is ≤ 10
```

1. A process runs **without preemption** until it has used `round(0.4 × quantum)` of its quantum.
2. After that, if another ready process has a lower factor, the running process is **swapped out**: its unused quantum is added to its quantum, and it swaps places in the queue with the process that replaces it.
3. If it **uses its whole quantum** and still has work, its quantum is **doubled** and it moves to the back of the queue.
4. When it **finishes**, its quantum is set to 0 and it leaves the queue.

Each swap and quantum change is written to the log as a `factor updated` line with the time, the two process names and the new quantum.

## 📊 Example Run

The sample workload from `starter.java`, entered in the GUI (Age 32, Context Switching 1):

| Process | Arrival | Burst | Priority | Quantum |
|---|:-:|:-:|:-:|:-:|
| P1 | 0 | 17 | 4 | 4 |
| P2 | 3 | 6 | 9 | 3 |
| P3 | 4 | 10 | 3 | 5 |
| P4 | 29 | 4 | 8 | 2 |

**AGAT** produces this timeline (real screenshot) and these segment lines in the log:

<p align="center">
  <img src="assets/agat-gantt__.png" alt="AGAT CPU Usage Gantt chart for P1 to P4" width="820" />
</p>


```text
P1 0 3 swapped
P2 3 6 finished it’s quantum
P1 6 8 swapped
P2 8 11 finishes executing
P3 11 13 swapped
P1 13 21 finished it’s quantum
P3 21 24 swapped
P1 24 28 finishes executing
P3 28 33 finishes executing
P4 33 35 finished it’s quantum
P4 35 37 finishes executing
```

Real **Priority** output for the same workload (correct per process; the averages are rounded down, 11.25 and 20.5):

```text
P1 ,Waiting Time :0 ,Turnaround Time :17
P3 ,Waiting Time :14 ,Turnaround Time :24
P4 ,Waiting Time :0 ,Turnaround Time :4
P2 ,Waiting Time :31 ,Turnaround Time :37
The average waiting is : 11
The average Turnaround is : 20
P1 0 17 Done
P3 18 28 Done
P4 29 33 Done
P2 34 40 Done
```

> [!WARNING]
> **Known issues (found by running each scheduler):**
> - **SRTF hangs** (`OutOfMemoryError`) once the clock passes a *finished* process's arrival time + Age: the aging check does not skip finished processes, so it keeps picking one. With the default Age of 32 the sample above hangs; with Age 1000 it completes.
> - **Statistics for SRTF and AGAT are wrong.** The log takes the waiting time from a process's *first* run only, and divides the averages by the number of timeline segments instead of the number of processes. For the AGAT run above it prints P1 = 0 / 14 and averages 1 / 3; the correct values are P1 waiting 11, turnaround 28, and averages 9 / 18.25.
> - **Idle CPU time is not handled** in Priority, SJF and AGAT: if no process has arrived yet, the next one is started early. A process arriving at 10 after the CPU went idle at 3 runs from 3 and gets a waiting time of −7.
> - All averages use integer division.
> - The process list is drawn **behind** the white panel (both use absolute positions), so the rows disappear after the window repaints, and the table has no column header.
> - Pressing **Run** with no processes throws an exception (`IndexOutOfBoundsException`, or a division by zero for SRTF) and nothing opens.

## 🛠️ Tech Stack

| Area | Technologies |
|---|---|
| **Language** | Java 14+ (uses java.io.Serial; the IntelliJ project targets JDK 17) |
| **GUI** | Java Swing (JTable, radio buttons, dialogs) |
| **Charts** | JFreeChart 1.5.3 (Gantt chart), JCommon 1.0.24 |
| **Algorithms** | Non-preemptive Priority, Non-preemptive SJF, SRTF, AGAT (adaptive quantum round robin), Aging (Priority, SJF, SRTF) |

## 📁 Project Structure

```text
CPU-Scheduling-Simulator
├── src/
│   ├── Main/
│   │   ├── GUI.java            # main window: process list, scheduler choice, Age, Context Switching, Run
│   │   ├── AddProcess.java     # "+" dialog: name, arrival, burst, priority, quantum
│   │   ├── starter.java        # runs the selected scheduler (+ a sample workload in comments)
│   │   ├── PlotWindow.java     # JFreeChart Gantt chart and the statistics text
│   │   ├── Info.java           # log window
│   │   └── Process.java, duration.java
│   ├── PriorityScheduling/PriorityScheduling.java
│   ├── shortestJobFirst/shortestJobFirst.java
│   ├── SRTF/SRTF.java
│   └── AGAT/AGAT.java
├── jar_files/                  # jfreechart-1.5.3.jar, jcommon-1.0.24.jar
└── out/                        # compiled classes (committed)
```

## 🚀 Getting Started

**Prerequisites:** JDK 14 or newer (JDK 8 and 11 fail on `java.io.Serial`).

```bash
git clone https://github.com/KhaledAshrafH/CPU-Scheduling-Simulator.git
cd CPU-Scheduling-Simulator
javac -cp "jar_files/*" -d bin $(find src -name "*.java")
java -cp "bin:jar_files/*" Main.GUI
```

On Windows, use `;` instead of `:` in the class path. In IntelliJ IDEA, open the folder: the JFreeChart jars are already set up as a library.

1. Press **+** and fill in every field of the dialog, then **Add** (a missing or non-numeric field shows "Please Fill All Fields."). Add as many processes as you need, then close the dialog.
2. To remove a process, select its row and press **−**.
3. Choose a scheduler, set **Age** and **Context Switching**, and press **Run**.

## 📄 License

Distributed under the **MIT License**. See [`LICENSE.md`](LICENSE.md) for details.

---

<div align="center">
  <sub>Built by <a href="https://github.com/KhaledAshrafH">Khaled Ashraf</a> &nbsp;·&nbsp; <a href="https://khaledashraf.vercel.app/en">Portfolio</a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/5aleda4rf">LinkedIn</a></sub>
  <br />
  <sub>If you find this project useful, consider giving it a ⭐</sub>
</div>
