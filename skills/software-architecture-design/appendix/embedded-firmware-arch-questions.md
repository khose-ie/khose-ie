# Embedded Firmware Questions

This document lists the question dimensions that should be asked to gather necessary information for designing the architecture of an embedded firmware system.

The questions cover various aspects such as hardware constraints, real-time requirements, communication protocols, power management, and other critical factors that influence the architecture of embedded firmware.



- [Background and Context](#background-and-context)
- [Hardware and Platform Constraints](#hardware-and-platform-constraints)
- [Firmware Architecture and Layering](#firmware-architecture-and-layering)
- [Communication and Integration](#communication-and-integration)
- [Storage and Data Management](#storage-and-data-management)
- [Real-Time and Safety Requirements](#real-time-and-safety-requirements)
- [Reliability, Diagnostics, and Update Strategy](#reliability-diagnostics-and-update-strategy)



## Background and Context

For the background and context, consider the following questions.



- **Product Purpose and Core Problem**

  What is the core problem the firmware must solve? What are the expected business or user outcomes?



- **Operational Scenarios**

  In which scenarios will the device run (normal operation, degraded mode, field maintenance, factory mode)?



- **Scope and Boundaries**

  Which responsibilities belong to firmware, and which are out of scope (cloud/backend/mobile app/host PC)?



- **Existing Assets**

  Are there existing bootloaders, BSPs, middleware, protocol stacks, or legacy firmware modules that must be reused?



## Hardware and Platform Constraints

For hardware and platform constraints, consider the following questions.



- **MCU/SoC and Core Resources**

  What is the target chip family, core architecture, clock plan, RAM/Flash budget, and external storage availability?



- **Peripheral Set**

  Which peripherals are required (UART/SPI/I2C/CAN/USB/Ethernet/ADC/PWM/RTC/Watchdog), and are there any exclusive pin conflicts?



- **Board Variants**

  Are there multiple PCB variants? If yes, how should firmware separate common logic and variant-specific drivers/configuration?



- **Power Constraints**

  Are there battery and low-power constraints? Which power states are required (active/sleep/standby/deep sleep)?



## Firmware Architecture and Layering

For firmware architecture and layering, consider the following questions.



- **Architecture Style**

  Which architecture style is preferred?

  A. Bare-metal super loop  
  B. Event-driven cooperative scheduler  
  C. RTOS-based layered architecture  
  D. Hybrid (critical loop + RTOS tasks)  
  E. Other/custom



- **Layered Structure**

  How should layers be organized? Suggested layers:

  - Platform Layer (HAL/BSP, Driver, Open Source Protocol Stack)
  - Middleware Layer (Unified Interface Encapsulation)
  - Service Layer (protocol/service manager)
  - Application Layer (use-case logic)
  - Common Lib Layer (cross the 4 layers above, providing shared utilities and helper functions, like logging, error handling, and math utilities)




- **Module Boundaries**

  Which modules are core modules (sensor acquisition, control logic, communication stack, diagnostics, update manager)?
  What are the ownership and dependency boundaries?



## Communication and Integration

For communication and integration, consider the following questions.



- **Internal Communication Pattern**

  How should modules communicate?

  A. Direct function call  
  B. Message queue/mailbox  
  C. Event bus/pub-sub  
  D. Shared data with synchronization  
  E. Hybrid



- **External Protocols**

  Which external protocols are mandatory (CAN, Modbus, BLE, USB CDC/HID, proprietary UART protocol)?
  What are the framing, timeout, retry, and error-detection requirements?



- **Time Synchronization**

  Is time synchronization required (RTC sync, host time sync, GPS/NTP gateway sync)?



- **Security Requirements for Communication**

  Is secure boot, secure channel, authentication, key storage, or anti-replay required?



## Storage and Data Management

For storage and data management, consider the following questions.



- **Persistent Data Types**

  Which data must be persisted (calibration data, device configuration, logs, counters, fault history)?



- **Storage Medium**

  Where will data be stored?

  A. Internal Flash  
  B. External NOR/NAND  
  C. EEPROM/FRAM  
  D. SD card  
  E. Hybrid



- **Data Integrity Strategy**

  How should integrity be protected (CRC, dual-bank, journaling, versioning, wear leveling)?



- **Data Migration**

  How will persistent data schema/version migration be handled across firmware upgrades?



## Real-Time and Safety Requirements

For real-time and safety requirements, consider the following questions.



- **Timing Targets**

  What are the required loop frequencies, response deadlines, startup time constraints, and jitter limits?



- **Task Criticality**

  Which tasks are safety-critical, mission-critical, or best-effort?



- **Safety Standards**

  Are there compliance requirements (IEC 61508, ISO 26262, DO-178C, IEC 62304, etc.)?



- **Fault Handling Policy**

  What is the expected behavior on fault (safe shutdown, degraded mode, reset, watchdog-triggered recovery)?



## Reliability, Diagnostics, and Update Strategy

For reliability, diagnostics, and update strategy, consider the following questions.



- **Diagnostic Strategy**

  Which diagnostics are required (self-test, power-on test, runtime health check, built-in test, fault codes)?



- **Observability**

  What logs/metrics/traces are required in production and in debug builds?



- **Firmware Update Strategy**

  How should updates be delivered?

  A. Wired host tool update  
  B. OTA update  
  C. Factory-only update  
  D. Dual strategy (factory + field OTA)



- **Rollback and Recovery**

  Is A/B partitioning required? What are rollback conditions and bootloader recovery rules?

