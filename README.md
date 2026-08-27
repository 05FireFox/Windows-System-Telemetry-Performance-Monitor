# Windows System Telemetry & Performance Monitor

## Overview

The **Windows System Telemetry & Performance Monitor** is a powerful, lightweight toolkit designed for diagnosing device performance and reliability issues. It consists of two main components:
1. **A C++ Core Backend**: Collects real-time system telemetry on Windows devices using the native Windows Performance Data Helper (PDH) API, operating with minimal overhead and zero external framework dependencies. It actively monitors system-wide and per-process resource consumption and logs anomalies to a CSV file.
2. **A React Frontend Dashboard**: A premium, responsive web interface built with React and Vite to beautifully visualize the telemetry data, complete with interactive charts and an anomaly alert system.

## What Problem Does This Solve?

Diagnosing transient system slowdowns, battery drain, and application memory leaks can be incredibly challenging. Standard Task Manager provides a snapshot, but capturing intermittent issues requires continuous, low-overhead monitoring. 

This tool serves reliability and performance engineers by:
1. **Capturing baseline metrics**: Continuously logging CPU, Memory, and Disk I/O for post-incident graphing and analysis.
2. **Isolating problematic processes**: Tracking the working set memory of a specific application to pinpoint leaks.
3. **Automated Anomaly Detection**: Proactively flagging anomalous behavior without requiring manual log review.

## Architecture

### 1. The C++ Backend (PDH API)
The backend utilizes the Windows Performance Data Helper (PDH) API for querying system counters:
- **System-wide Metrics**: Queries `% Processor Time`, `Available MBytes`, and `Current Disk Queue Length`.
- **Per-Process Metrics**: When invoked with `--target-pid`, it tracks `Working Set` memory specific to the target process.
- **Anomaly Detection**: Uses a rolling average and standard deviation over a sliding window (ring buffer) to identify spikes in CPU/Disk usage or monotonic increases in memory (leaks).

### 2. The React Frontend Dashboard
The frontend is a purely client-side React application that runs locally.
- **Premium Design**: Dark mode aesthetic, glassmorphism, and responsive grid layouts.
- **Interactive Visualization**: Uses `recharts` to render real-time area charts for all collected metrics.
- **Live Connection**: The frontend can automatically poll the backend's generated `sysmon_log.csv` file for live updates, or accept a manual drag-and-drop upload.

---

## Getting Started

### Prerequisites
- **Backend**: Windows OS, CMake (3.10+), C++17 Compiler (MSVC recommended).
- **Frontend**: Node.js and npm.

### Building and Running the Backend

1. Open the **x64 Native Tools Command Prompt for VS**.
2. Navigate to the project root and build with CMake:
   ```bash
   mkdir build
   cd build
   cmake ..
   cmake --build . --config Release
   ```
3. Run the tool. To enable live connection with the frontend, output the log to the frontend's public directory:
   ```bash
   # Monitor system-wide telemetry
   build\Release\SysmonPerf.exe > frontend\public\sysmon_log.csv
   
   # Or target a specific process (e.g., PID 1234)
   build\Release\SysmonPerf.exe --target-pid 1234 > frontend\public\sysmon_log.csv
   ```

### Running the Frontend Dashboard

1. Navigate to the `frontend` directory:
   ```bash
   cd frontend
   npm install
   npm run dev
   ```
2. Open your browser to the local address (usually `http://localhost:5173`).
3. Click **"Connect to Live Backend"** to start pulling real-time data, or manually drag and drop a generated CSV file into the upload zone!

---

## Testing with LeakSimulator

This project includes a companion `LeakSimulator` executable designed to intentionally leak memory, which is perfect for testing the anomaly detection engine.

1. Build the project as described above.
2. Run `build\Release\LeakSimulator.exe`. It will print its PID to the console.
3. In a separate terminal, start the monitor targeting that PID:
   ```bash
   build\Release\SysmonPerf.exe --target-pid <LeakSimulator_PID>
   ```
4. Observe as the C++ tool detects the monotonic memory growth and flags the leak, and watch the visual representation in the React dashboard!
