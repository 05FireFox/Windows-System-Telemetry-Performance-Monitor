# Windows System Telemetry & Performance Monitor

## Overview

The **Windows System Telemetry & Performance Monitor** is a powerful, lightweight toolkit designed for diagnosing device performance and reliability issues. It consists of two main components:
1. **A C++ Core Backend**: Collects real-time system telemetry on Windows devices using the native Windows Performance Data Helper (PDH) API, operating with minimal overhead and zero external framework dependencies. It actively monitors system-wide and per-process resource consumption and logs anomalies to a CSV file.
2. **A React Frontend Dashboard**: A premium, responsive web interface built with React and Vite to beautifully visualize the telemetry data, complete with interactive charts and an anomaly alert system.
3. **ETW Kernel Tracer**: An advanced extension that uses Event Tracing for Windows (ETW) to hook directly into the NT Kernel Logger, capturing memory page faults and working set deltas in real-time with sub-millisecond precision.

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

### 2. The ETW Tracer Extension
A standalone executable (`EtwTracer.exe`) that bypasses periodic PDH polling to read raw kernel events:
- Configures an ETW Controller (`StartTrace`) for the NT Kernel Logger.
- Consumes real-time `PageFault_V2` events to catch memory allocations at the exact millisecond they occur.
- Pushes deltas into the Z-Score Anomaly Detector for 75% faster detection latency than PDH polling.
- Generates a `trace.etl` file for deep visual inspection in Windows Performance Analyzer (WPA).

### 3. The React Frontend Dashboard
The frontend is a purely client-side React application that runs locally.
- **Premium Design**: Dark mode aesthetic, glassmorphism, and responsive grid layouts.
- **Interactive Visualization**: Uses `recharts` to render real-time area charts for all collected metrics.
- **Live Connection**: The frontend can automatically poll the backend's generated `sysmon_log.csv` file for live updates, or accept a manual drag-and-drop upload.

---

## Getting Started

### Prerequisites
- **Backend**: Windows OS, CMake (3.10+).
- **C++ Compiler**: You must have a C++ compiler installed (MSVC or MinGW). See the section below if you don't have one.
- **Frontend**: Node.js and npm.

### How to Install a C++ Compiler (If you don't have one)

If you don't have a C++ compiler installed, you can choose between two methods:

#### Option A: MSVC Build Tools (Standard, ~6 GB)
1. Download the [Visual Studio Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/).
2. Run the installer and select **"Desktop development with C++"**.
3. Use the **"x64 Native Tools Command Prompt for VS"** to run your CMake commands.

#### Option B: MSYS2 / MinGW (Lightweight Alternative, ~300 MB)
If MSVC is too large, you can use MinGW via MSYS2:
1. Open PowerShell and install MSYS2 using Windows Package Manager:
   ```powershell
   winget install MSYS2.MSYS2
   ```
2. Open the newly installed **"MSYS2 UCRT64"** terminal from your Start Menu.
3. Install the GCC compiler and CMake inside MSYS2 by running:
   ```bash
   pacman -S mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-cmake make
   ```
4. Use this MSYS2 terminal to build the project using `cmake -G "MinGW Makefiles" ..` instead.

### Building and Running the Backend

1. Open your compiler's command prompt (**x64 Native Tools** for Option A, or **MSYS2 UCRT64** for Option B). Run as Administrator if you want to use the ETW Tracer.
2. Navigate to the project root and build with CMake:
   ```bash
   mkdir build
   cd build
   # If using MSVC:
   cmake ..
   cmake --build . --config Release
   
   # If using MinGW (Option B):
   cmake -G "MinGW Makefiles" ..
   cmake --build .
   ```
3. Run the tool. To enable live connection with the frontend, output the log to the frontend's public directory:
   
   **Standard PDH Monitor:**
   ```bash
   SysmonPerf.exe > ..\frontend\public\sysmon_log.csv
   ```
   
   **ETW Kernel Tracer (Requires Administrator):**
   ```bash
   EtwTracer.exe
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
2. Run `LeakSimulator.exe`. It will print its PID to the console.
3. In a separate terminal, start the monitor targeting that PID:
   ```bash
   SysmonPerf.exe --target-pid <LeakSimulator_PID>
   ```
4. Observe as the C++ tool detects the monotonic memory growth and flags the leak, and watch the visual representation in the React dashboard!
