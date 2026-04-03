

---

#  CPU Scheduling Simulator (C++)

##  Overview

This project is a **CPU Scheduling Simulator** implemented in C++, designed to demonstrate how different scheduling algorithms work in an operating system.

It allows users to simulate and compare multiple scheduling techniques based on process execution, waiting time, and priority.

---

##  Features

* Multiple scheduling algorithms:

  * First Come First Served (FCFS)
  * Shortest Job First (SJF)
  * Priority Scheduling
  * Round Robin (RR)
  * Multilevel Queue Scheduling
* Dynamic process generation
* Calculation of:

  * Waiting Time
  * Average Waiting Time
* Menu-driven interface for easy interaction
* Option to regenerate and clear processes

---

##  Concepts Used

* Operating Systems (CPU Scheduling)
* Data Structures (Arrays, Queues)
* Sorting (for SJF & Priority)
* Simulation-based problem solving

---

##  How to Run

###  Compile

```bash
g++ main.cpp -o main
```

### 🔹 Run

```bash
./main
```

---

##  Sample Output

```
Choose a scheduling algorithm:
1. First Come First Served (FCFS)
2. Shortest Job First (SJF)
3. Priority Scheduling
4. Round Robin (RR)
5. Multilevel Queue Scheduling

FCFS Scheduling:
Process Burst Time   Priority   Waiting Time
0       12           1          0
1       13           2          12
...
Average Waiting Time: 63
```

---

##  Algorithms Implemented

### 1️ First Come First Served (FCFS)

* Executes processes in arrival order
* Simple but may cause high waiting time

### 2️ Shortest Job First (SJF)

* Selects process with smallest burst time
* Optimizes average waiting time

### 3️ Priority Scheduling

* Executes based on priority level
* Lower value = higher priority

### 4️ Round Robin (RR)

* Uses time quantum for fair execution
* Prevents starvation

### 5️ Multilevel Queue Scheduling

* Divides processes into multiple queues
* Each queue follows its own scheduling strategy

---

##  Key Observations

* FCFS can lead to high waiting time for shorter processes
* SJF reduces average waiting time but may cause starvation
* Priority scheduling depends heavily on priority assignment
* Round Robin ensures fairness among processes

---

##  Future Improvements

* Add Gantt Chart visualization
* Support dynamic user input instead of generated processes
* Implement more advanced algorithms (e.g., Multilevel Feedback Queue)

---

##  Author

**Raj Nandini Singh**
B.Tech Computer Science | 2026

---


