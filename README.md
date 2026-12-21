# FreeRTOS-Based-Multi-Sensor-Monitoring-Node
Real-Time Multi-Sensor Monitoring System using STM32, Embedded C and FreeRTOS

## 1. Project Overview

The FreeRTOS-Based Multi-Sensor Monitoring Node is an embedded systems project designed to monitor multiple environmental parameters simultaneously using an STM32 microcontroller and FreeRTOS.

The system collects environmental information from multiple sensors, processes sensor readings and manages different monitoring operations through independent RTOS tasks.

FreeRTOS provides multitasking capabilities, task scheduling, inter-task communication and synchronization to ensure organized and predictable firmware execution.

## 2. Project Objectives

- Develop multitasking firmware using Embedded C.
- Interface multiple sensors with an STM32 microcontroller.
- Implement FreeRTOS task scheduling.
- Implement queues for inter-task communication.
- Use semaphores for task synchronization.
- Implement hardware interrupt handling.
- Monitor and process multiple sensor readings.
- Display real-time monitoring information.

## 3. Hardware Components

| Component | Function |
|---|---|
| STM32 NUCLEO-F446RE | Main microcontroller |
| DHT22 | Temperature and humidity monitoring |
| MQ-135 | Air-quality sensing |
| LDR | Light intensity monitoring |
| OLED Display | Display sensor readings |
| Buzzer | Abnormal-condition alerts |
| Breadboard | Hardware prototyping |

*These are the proposed components. Final hardware selection and pin configurations will be documented during implementation.*

## 4. Software Requirements

| Software | Purpose |
|---|---|
| STM32CubeIDE | Firmware development |
| FreeRTOS | Real-time task management |
| Embedded C | Firmware programming |
| Git | Version control |
| GitHub | Source-code management |
| Proteus | Circuit design and supported hardware simulation |

## 5. System Architecture

The STM32 microcontroller acts as the central processing unit.

The proposed system architecture consists of:

1. Sensor Data Acquisition
2. FreeRTOS Task Management
3. Inter-Task Communication
4. Data Processing
5. Display and Alert Management

## 6. FreeRTOS Task Architecture

The system is planned around four primary tasks.

| Task | Responsibility |
|---|---|
| Temperature Task | Collect temperature and humidity readings |
| Air Quality Task | Collect air-quality sensor readings |
| Light Monitoring Task | Measure light intensity |
| Display Task | Process and display collected readings |

### FreeRTOS Features

**Tasks:** Independent firmware execution units responsible for individual monitoring operations.

**Queues:** Transfer sensor data safely between different tasks.

**Semaphores:** Synchronize tasks and coordinate access to shared resources.

**Scheduler:** Controls task execution based on task priority and readiness.

**Interrupts:** Handle hardware events and notify appropriate RTOS tasks.

## 7. Working Principle

1. The sensors collect environmental information.
2. The STM32 acquires the sensor readings.
3. FreeRTOS schedules the individual monitoring tasks.
4. Sensor tasks transfer readings through queues.
5. The processing task handles the collected information.
6. The display task updates the monitoring interface.
7. The buzzer can generate alerts when predefined thresholds are exceeded.

## 8. Applications

- Industrial environment monitoring.
- Server room monitoring.
- Smart building automation.
- Greenhouse monitoring.
- Laboratory environment monitoring.
- Warehouse environmental monitoring.

## 10. Expected Outcome

A working STM32-based environmental monitoring node capable of collecting multiple sensor readings and managing monitoring operations through FreeRTOS multitasking.

The final implementation will demonstrate Embedded C programming, STM32 peripheral interfacing, real-time task scheduling, interrupt handling and inter-task communication.

## 11. Project Status

Currently under development.

Hardware implementation, firmware validation and simulation results will be added as development progresses.
