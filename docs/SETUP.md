# Harness Setup & Documentation

## 1. Environment Setup

### Prerequisites
- Python 3.10+
- ROS2 Humble
- Unitree G1 SDK
- `cli-anything` library

### Installation
1.  **Clone the repository:**
    ```bash
    git clone https://github.com/dhhl/unitree-g1-edu-harness.git
    cd unitree-g1-edu-harness
    ```
2.  **Create a virtual environment:**
    ```bash
    python -m venv .venv
    source .venv/bin/activate
    ```
3.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

## 2. Harness Structure
The harness will be structured to map high-level commands to the robot's ROS topics and SDK functions.

**Example Commands:**
- `g1 --state` (Get robot's current status)
- `g1 move --forward 1.5` (Move forward 1.5 meters)
- `g1 gesture --wave` (Perform a wave gesture)
- `g1 task --fetch "bottle" --location "kitchen"` (Execute a complex task)

## 3. Testing Procedures
Each command will have a corresponding unit test to ensure reliability.

- **Simulation Tests:** Commands will first be tested in a ROS/Gazebo simulation environment.
- **Hardware Tests:** Once validated in simulation, commands will be tested on the physical G1 EDU robot in a controlled environment.

This document will be expanded as the harness is developed.
