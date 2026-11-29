# ECG Heart Rate Monitor

**AD8232 ECG Sensor · Arduino · Python · Real-Time Signal Processing**

A portable, single-lead ECG monitoring prototype that acquires an ECG signal using an AD8232 sensor and an Arduino, then processes and visualizes the incoming signal on a Python dashboard.

The project brings together biomedical signal acquisition, digital signal processing (DSP), heart-rate estimation, and a live graphical interface.

---

## Project Overview

The system is organized into two main parts:

1. **Hardware acquisition:** The AD8232 module picks up a single-lead ECG signal. An Arduino samples the sensor output and sends the readings to a computer over USB serial.
2. **Software processing and visualization:** A Python application receives the serial data, processes the signal, estimates beats per minute (BPM), and displays the waveform and monitoring information in real time.

## Features

- **Live ECG waveform:** A dark, bedside-monitor-inspired interface with an ECG grid and a phosphor-green trace.
- **Sweeping display:** A fixed time window that moves from left to right rather than scrolling the entire waveform.
- **Signal conditioning:** A digital filtering pipeline intended to reduce baseline wander, muscle noise, and power-line interference.
- **Heart-rate estimation:** R-peak detection using an adaptive threshold and beat-to-beat (R–R) timing to estimate BPM.
- **Lead-off indication:** A warning when the electrodes are disconnected, based on the lead-status information available from the hardware.
- **Live diagnostics:** Sampling and data-stream information displayed alongside the waveform.
- **Responsive rendering:** Serial acquisition runs separately from the graphical update loop so incoming samples can be handled without blocking the display.

> **Note:** This is an educational prototype. Its signal processing and heart-rate estimates are intended for learning and experimentation, not clinical use.

## Hardware Requirements



<table>
  <tr>
    <td width="180">
      <img src="docs/images/Arduino%20uno%20R3.png.png" width="160">
    </td>
    <td>
      <b>1. Arduino Uno R3</b><br>
      Reads the ECG sensor output and sends sampled data to the computer through USB serial communication.
    </td>
  </tr>

  <tr>
    <td>
      <img src="docs/images/AD8238%20Heart%20Mnitor.png.png" width="160">
    </td>
    <td>
      <b>2. AD8232 ECG Sensor Module</b><br>
      An analog front-end module used to acquire single-lead ECG signals.
    </td>
  </tr>

  <tr>
    <td>
      <img src="docs/images/ECG%20electrodes.png" width="160">
    </td>
    <td>
      <b>3. ECG Electrodes and Lead Wires</b><br>
      Connect the ECG sensor to the measurement points for signal acquisition.
    </td>
  </tr>

  <tr>
    <td>
      <img src="docs/images/led%27s.jpg" width="160">
    </td>
    <td>
      <b>4. LED</b><br>
      Provides visual status indication for the system.
    </td>
  </tr>

  <tr>
    <td>
      <img src="docs/images/buzzer.jpg" width="160">
    </td>
    <td>
      <b>5. Buzzer</b><br>
      Provides audible heartbeat or alert indication.
    </td>
  </tr>

  <tr>
    <td>
      <img src="docs/images/220-ohm-resistor-550x550.png" width="160">
    </td>
    <td>
      <b>6. 220 Ω Resistors</b><br>
      Used for current limiting in the indicator LED circuit.
    </td>
  </tr>

  <tr>
    <td>
      <img src="docs/images/breadboard.jpg" width="160">
    </td>
    <td>
      <b>7. Breadboard</b><br>
      Used to assemble and test the ECG circuit without permanent soldering.
    </td>
  </tr>

  <tr>
    <td>
      <img src="docs/images/jumperwires.jpg" width="160">
    </td>
    <td>
      <b>8. Jumper Wires</b><br>
      Used to establish electrical connections between the Arduino, ECG sensor, and other circuit components.
    </td>
  </tr>

  <tr>
    <td>
      <img src="docs/images/USB%20cable.jpg" width="160">
    </td>
    <td>
      <b>9. USB Cable</b><br>
      Connects the Arduino to the computer for power and serial data transfer.
    </td>
  </tr>
</table>


## Software Requirements

- **Arduino IDE** — to open and upload the Arduino firmware.
- **Python 3** — to run the desktop monitoring application.
- **PyQt5** — graphical user interface.
- **PyQtGraph** — fast real-time waveform plotting.
- **NumPy and SciPy** — numerical operations and digital signal processing.
- **PySerial** — serial communication with the Arduino.

## System Workflow

```text
ECG Electrodes
      │
      ▼
 AD8232 Sensor
      │ Analog ECG signal
      ▼
 Arduino Uno / Nano
      │ Serial samples over USB
      ▼
 Python Serial Reader
      │
      ▼
 Thread-safe Sample Queue
      │
      ▼
 Digital Signal Processing
 (baseline / noise filtering)
      │
      ▼
 R-Peak Detection ───► R–R interval ───► BPM estimate
      │
      ▼
 Live ECG Dashboard
 (waveform · BPM · lead status · diagnostics)
```

## Signal Processing and BPM Estimation

The software processing flow is designed around these stages:

1. **Baseline-wander reduction:** A high-pass filter helps reduce slow changes in the ECG baseline.
2. **Noise reduction:** A low-pass filter helps smooth higher-frequency noise.
3. **Power-line interference reduction:** A notch filter can be used to attenuate local mains-frequency interference (50 Hz or 60 Hz, depending on the environment and configuration).
4. **R-peak detection:** An adaptive threshold is applied to the filtered signal to identify likely heartbeat peaks.
5. **BPM calculation:** The time interval between successive detected R-peaks is used to estimate heart rate:

   [
   BPM = \frac{60}{RR\ interval\ (seconds)}
   ]

The filters and peak-detection method are simplified for a learning prototype; they are not a validated clinical ECG-analysis algorithm.

## How to Run

### 1. Upload the Arduino firmware

1. Connect the Arduino to your computer using USB.
2. Open the Arduino sketch in the Arduino IDE.
3. Select the correct board and serial port.
4. Upload the sketch.

### 2. Install the Python dependencies

Open a terminal in the project directory and run:

```bash
python -m pip install numpy scipy pyserial pyqtgraph PyQt5
```

### 3. Run in simulation mode

To launch the dashboard with simulated ECG data (without a connected sensor), run:

```bash
python software/ECG_Monitor.py --simulate
```

### 4. Run with the Arduino

Replace `COM3` with the serial port assigned to your Arduino:

```bash
python software/ECG_Monitor.py --port COM3
```

On systems that do not use Windows COM ports, provide the appropriate serial device name.

## Repository Structure

The project is intended to keep the hardware firmware and the Python monitoring application organized separately:

```text
ECG-Heart-rate-Monitor/
├── firmware/          # Arduino firmware
├── software/          # Python monitoring application
├── docs/              # Supporting documentation and images
└── README.md          # Project documentation
```

The exact files and folder names may be updated as the repository is populated.

## Learning Outcomes

This project is a hands-on exploration of:

- Single-lead ECG signal acquisition using the AD8232 module
- Microcontroller-based analog signal sampling
- Serial communication between embedded hardware and a computer
- Digital filtering and basic biomedical signal processing
- R-peak detection and R–R interval-based heart-rate estimation
- Real-time data visualization and concurrent software design

## Disclaimer

**This project is for educational and demonstration purposes only.** It is not a certified medical device and must not be used to diagnose, monitor, or make decisions about any medical condition. Do not use its readings as a substitute for professional medical equipment or advice.
