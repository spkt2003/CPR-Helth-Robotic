# 🫀 CPR Health Robotic — CPR Training Game

An IoT-based **CPR training game** built with **Node-RED Dashboard** that uses real-time camera tracking and LED color detection to evaluate chest compression quality on a CPR training manikin.

## 📸 Project Demo

![CPR Training Game Dashboard](img/cpr.jpg)

> The dashboard running on a monitor alongside a CPR training manikin. The interface displays a real-time CPR animation, game controls (1-player / 2-player modes), and a live game status panel with timer and progress tracking.

## 🎯 Overview

This project gamifies CPR training by turning a standard CPR manikin with LED feedback into an interactive, timed challenge. A webcam captures the manikin's LED indicators in real time, and the system uses **computer vision (color detection)** to determine whether the trainee is performing compressions at the correct rate and depth.

### How It Works

1. A **webcam** monitors the CPR manikin's built-in LED indicators
2. The system performs **real-time color detection** (Green / Yellow / Red) via canvas-based image processing
3. LED colors are mapped to compression quality:
   - 🟢 **Green (2 LEDs)** — Correct rhythm (100–120 compressions/min)
   - 🟡 **Yellow** — Adjust rhythm (too fast or too slow)
   - 🔴 **Red** — Immediate fail (insufficient compression depth or incorrect form)
4. The game tracks time, provides live audio/visual feedback, and determines pass/fail

## 🕹️ Game Modes

| Mode | Duration | Description |
|------|----------|-------------|
| **1 Player** | 1 minute | Solo CPR challenge — maintain proper form for 60 seconds |
| **2 Players** | 2 minutes | Team CPR challenge — switch rescuers at the 1-minute mark (within 5 seconds) |

## 🧩 System Components

| Component | Description |
|-----------|-------------|
| **CPR Animation** | Displays real-time CPR animation, win/lose screens, and main page |
| **Camera + LED Tracking** | Webcam feed with single-color BFS-based detection (G → Y → R priority) |
| **Game Control Panel** | Mode selection (1P / 2P), start, stop, and reset controls |
| **Game Logic Engine** | Core game rules — LED evaluation, timer, pass/fail conditions |
| **Game Status Display** | Live timer, progress bar, feedback messages, and result screen |
| **Sound Effects** | Audio feedback for each LED state, win, and lose events |
| **Game Logger** | Records game history (last 50 sessions) for review |

## 🛠️ Tech Stack

- **[Node-RED](https://nodered.org/)** — Flow-based IoT programming platform
- **Node-RED Dashboard** (`node-red-dashboard v3.6.6`) — Web UI framework
- **JavaScript** — Client-side camera access, canvas image processing, and game logic
- **Web APIs** — `getUserMedia`, `Canvas 2D`, `Web Audio API`

## 📋 Prerequisites

- [Node.js](https://nodejs.org/) (v14 or higher)
- [Node-RED](https://nodered.org/docs/getting-started/) installed globally or locally
- `node-red-dashboard` palette installed
- A webcam
- A CPR training manikin with LED indicators

## 🚀 Getting Started

### 1. Install Node-RED

```bash
npm install -g node-red
```

### 2. Install Node-RED Dashboard

```bash
cd ~/.node-red
npm install node-red-dashboard
```

### 3. Import the Flow

1. Start Node-RED: `node-red`
2. Open the editor at `http://localhost:1880`
3. Go to **Menu → Import → Clipboard**
4. Paste the contents of `flows(4).json`
5. Click **Deploy**

### 4. Open the Dashboard

Navigate to `http://localhost:1880/ui` to access the CPR Training Game dashboard.

### 5. Play the Game

1. Click **Start Camera** to enable the webcam
2. Select game mode (**1 Player** or **2 Players**)
3. Click **เริ่มเกม (Start Game)**
4. Begin chest compressions on the manikin
5. Watch the LED feedback and try to maintain green status!

## 📁 Project Structure

```
CPR-Health-Robotic-main/
├── flows(4).json    # Node-RED flow configuration (main application)
├── img/
│   └── cpr.jpg      # Project demo screenshot
└── README.md        # This file
```

## 📄 License

This project is for educational and training purposes.
