# Hi, I'm dvcknee

Digital Automotive Technology student at FPT University (formerly Software Engineering), focused on **Embedded Automotive Software** with strong software engineering and verification discipline.

### Focus Areas

- **Embedded & Automotive Core:** Embedded C (STM32 bare-metal, startup/linker), CAN (`500 kbps`, `.dbc`, E2E `Alive_Counter` / `CRC8`), FreeRTOS, Mini-UDS (`ISO 14229`), and **`AUTOSAR-inspired`** layered architecture (`SWC / RTE / BSW / MCAL`).
- **Verification & SE Tooling:** SIL-first workflow (`Wokwi STM32`, Linux SocketCAN `vcan0`, `python-can` / `cantools`), host-side unit testing (**Unity**), static analysis (**`cppcheck`**), and **GitHub Actions CI**.
- **Compute & ADAS (Secondary):** Linux (Ubuntu/WSL2), CMake, Modern C++14/17, and ROS 2 (C++).

### Active Capstone

- [**`mini-aeb-fcw-ecu`**](https://github.com/dvcknee/mini-aeb-fcw-ecu) — 2-Node STM32 Forward Collision Warning & Autonomous Emergency Braking (FCW/AEB) ECU network over CAN with E2E protection, Mini-UDS diagnostics, `AUTOSAR-inspired` layering, SIL verification (`vcan0` + Unity + `cppcheck` CI), and a ROS 2 bridge.

```mermaid
flowchart LR
    ROS2["ROS 2 Node (WSL2 / Ubuntu)"] <-->|SocketCAN / vcan0| BUS(("CAN Bus 500 kbps"))
    N1["Node 1: Sensor & FCW/AEB SWC\n(STM32 / SIL)"] <-->|CAN + E2E + Mini-UDS| BUS
    N2["Node 2: Brake Actuator & Diagnostics\n(STM32 / SIL)"] <-->|CAN + E2E + Mini-UDS| BUS
```

### Engineering Principles

- **Verification-first:** Every module is validated via SIL (`vcan0`, Unity, `cppcheck`) before on-target bench testing (`STM32` + `SN65HVD230` + Logic Analyzer).
- **Embedded-safe C:** No runtime dynamic allocation (`malloc`), explicit fixed-width types (`stdint.h`), short ISRs, and deterministic RTOS tasks.
- **Honest scope:** Skills and modules are published only when backed by runnable, verified artifacts.
