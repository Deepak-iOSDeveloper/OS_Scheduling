# Adaptive Resource Allocation - Round Robin Scheduler

**Course Project: Operating Systems (OS)**

A **Python GUI application** that simulates **Adaptive Resource Allocation using Round Robin CPU Scheduling**.  
This project demonstrates key Operating Systems concepts including **CPU scheduling, process management, memory usage**, and **performance metrics calculation**.

---

## 📖 Project Overview

Efficient **CPU scheduling** and **resource allocation** are fundamental topics in Operating Systems. This project provides a **visual, interactive environment** for understanding how the **Round Robin (RR) scheduling algorithm** works when processes have **arrival times, burst times, and memory requirements**.

The application allows users to:

- Create multiple processes dynamically
- Drag and drop them into the scheduling pipeline
- Configure time quantum for RR scheduling
- Visualize execution metrics and performance charts

This makes the abstract OS concepts **tangible and easy to understand** for students.

---

## 🎯 Objectives

- Simulate **Round Robin CPU scheduling** with user-defined arrival times and time quantum.
- Track **waiting time (WT)**, **turnaround time (TAT)**, and **completion time (CT)** for each process.
- Compute **average WT, average TAT, average CT**, and **throughput**.
- Visualize **CPU pressure, memory usage**, and **waiting time** for each process.
- Enable **drag-and-drop scheduling** to let users manually decide the execution order.

---

## 🛠 Features

1. **Process Management**
   - Add processes with:
     - **Arrival Time (AT)**
     - **Burst Time (BT)**
     - **Memory/Space Requirement**
   - Unique **Process ID (PID)** auto-generated
2. **Interactive Pipeline**
   - Drag processes from **Process Pool** to **Algorithm Pipeline**
   - Set custom execution order visually
3. **Round Robin Scheduling**
   - Supports **configurable time quantum**
   - Only executes processes that have **arrived in CPU**
   - Handles **preemption** when remaining burst time exceeds quantum
4. **Performance Metrics**
   - **Completion Time (CT)**
   - **Waiting Time (WT)**
   - **Turnaround Time (TAT)**
   - **Average WT, TAT, CT**
   - **Throughput**
5. **Graphical Visualizations**
   - **CPU Pressure per Process**
   - **Memory Usage per Process**
   - **Waiting Time per Process**
   - Helps understand process execution behavior visually
6. **User-Friendly GUI**
   - Tkinter-based interactive interface
   - Real-time table and graph updates
   - Easy input and drag-and-drop support

---

## 🧩 How It Works

### 1. Process Input
- User enters **Arrival Time, Burst Time, Memory**.
- Clicks **Add Process** to add it to the **Process Pool**.
- The process is displayed as a draggable label with all details.

### 2. Pipeline Setup
- Drag and drop processes into the **Algorithm Pipeline**.
- Pipeline sets the **execution order** of processes.
- Time Quantum can be set before running the scheduler.

### 3. Round Robin Execution
- Scheduler iterates over processes in the pipeline.
- At each time unit:
  - Only **processes that have arrived** are considered.
  - If **remaining burst time > quantum**, process is preempted.
  - Otherwise, process runs to completion.
- **CPU Pressure** tracks total execution time per process.
- **Memory Usage** tracks memory allocated per process.

### 4. Metrics Calculation
- **Turnaround Time (TAT) = Completion Time (CT) - Arrival Time (AT)**
- **Waiting Time (WT) = TAT - Burst Time (BT)**
- **Throughput = Number of Processes / Total Completion Time**
- Metrics are displayed in a table and summarized below the table.

### 5. Visualization
- **Bar graphs** using matplotlib show:
  - CPU Pressure per process
  - Memory usage per process
  - Waiting time per process
- These help in understanding **system load and process efficiency**.

---

## 🖼 Screenshots

### Process Pool & Pipeline
![Process Pool](process_pool.png)

### Result Table & Metrics
![Result Table](result_table.png)

### CPU Pressure Graph
![CPU Graph](cpu_graph.png)

### Memory Usage Graph
![Memory Graph](memory_graph.png)

### Waiting Time Graph
![Waiting Time Graph](wt_graph.png)

> *Replace images with actual screenshots from your application.*

---

## ⚙️ Installation & Requirements

1. **Python 3** (Recommended: 3.8+)
2. Install required library:

```bash
pip install matplotlib
