## Embedded Firmware Function Design Questions

This document lists the question dimensions used to gather information for a vertical firmware feature that may cross HAL, driver, service, application, communication, storage, and diagnostic modules.



- [Functional Context](#functional-context)
- [Hardware Resources](#hardware-resources)
- [Execution and Real-Time Behavior](#execution-and-real-time-behavior)
- [Cross-Module Communication](#cross-module-communication)
- [State and Persistent Data](#state-and-persistent-data)
- [Power and Safety](#power-and-safety)
- [Error, Diagnostic, and Update Handling](#error-diagnostic-and-update-handling)
- [Observability and Acceptance](#observability-and-acceptance)



### Functional Context



- **Requirement and Use Case**

  Does a complete firmware requirement or use case exist? What are the acceptance criteria and boundary conditions?



- **Feature Scope**

  What operation does the feature complete from trigger to final state? Which firmware modules participate vertically across the flow?



- **Preconditions and Postconditions**

  What initialization, sensor state, communication state, or external input must exist before execution? What must be true after success or failure?



- **Board and Product Variants**

  Does the feature apply to all board revisions and product variants? Which variant-specific behavior or configuration is required?



### Hardware Resources



- **Pins and Peripherals**

  Which pins, timers, ADC channels, UART/SPI/I2C/CAN interfaces, USB functions, or external devices are used?



- **Conflict Check**

  Do any resource, pin, DMA channel, interrupt, clock, or peripheral assignments conflict with existing modules?



- **Interrupt and DMA Usage**

  Which interrupt vectors, priorities, DMA channels, or callback contexts are involved? What is prohibited from running in ISR context?



- **Memory Impact**

  What Flash and RAM are added or modified? Does the feature require stack, heap, static buffer, or DMA-bounded memory?



- **Peripheral State**

  How is peripheral ownership acquired, released, reset, and preserved across mode changes?



### Execution and Real-Time Behavior



- **Execution Context**

  Will the feature run in ISR, RTOS task, bare-metal loop, DMA callback, timer callback, or a combination?



- **Timing Requirements**

  What are the maximum latency, period, response deadline, jitter limit, startup time, and watchdog budget?



- **Scheduling**

  Which task priority or interrupt priority is required? Can execution starve or preempt another critical operation?



- **Blocking Operations**

  Which operations may block? What is the timeout policy and how is blocking prevented in critical contexts?



- **Concurrency and Reentrancy**

  Can the feature run concurrently or reentrantly? What locking, flags, queues, or critical sections are required?



### Cross-Module Communication



- **Internal Communication**

  How should modules exchange data?

  A. Direct function call  
  B. Message queue or mailbox  
  C. Event bus or notification  
  D. Shared state with synchronization  
  E. Hybrid



- **Protocol and Framing**

  Which external protocol or internal packet format is used? What are framing, encoding, timeout, retry, and sequence rules?



- **Timeout and Loss**

  How are lost responses, partial frames, stale frames, queue overflow, or protocol negotiation failures handled?



- **Data Direction and Ownership**

  Which module owns each input, output, buffer, and status value?



### State and Persistent Data



- **Feature State**

  Which states are required (idle, initializing, running, paused, fault, recovery)? Which module owns the state machine?



- **State Transitions**

  Which events trigger transitions, and which transitions are forbidden?



- **Persistent Data**

  Which calibration values, configuration, counters, logs, fault history, or device identity must persist?



- **Storage and Integrity**

  Which storage medium is used (internal Flash, EEPROM/FRAM, external Flash, SD card)? How are CRC, versioning, wear, corruption, and rollback handled?



- **Migration**

  How will persistent data change across firmware versions?



### Power and Safety



- **Power States**

  Which active, sleep, standby, wake, reset, or shutdown states are involved?



- **Wake and Resume**

  What triggers wakeup or resume? Which feature state must be restored or reinitialized?



- **Safety Criticality**

  Is the feature safety-critical or mission-critical? Which standards or certification requirements apply?



- **Safe Behavior**

  What is the required degraded or fail-safe behavior on sensor loss, power loss, communication loss, watchdog event, or hardware fault?



### Error, Diagnostic, and Update Handling



- **Error Scenarios**

  Which input, hardware, communication, timeout, resource, calibration, and state errors can occur?



- **Fault Codes**

  Which fault code, severity, latching behavior, and reset condition should be used?



- **Diagnostic Interfaces**

  What logs, counters, status registers, self-tests, or host-visible diagnostics are required?



- **Firmware Update**

  Does the feature change bootloader, partitioning, OTA, dual-bank, migration, or rollback behavior?



- **Recovery**

  What recovery, reset, retry, recalibration, or factory-restore procedure applies?



### Observability and Acceptance



- **Logging and Metrics**

  Which events and timing metrics must be available in debug and production builds?



- **Watchdog and Health**

  What health or liveness signal is required, and how is watchdog feeding bounded?



- **Acceptance Tests**

  Which tests cover normal flow, reset, timeout, repeated calls, partial completion, concurrency, power loss, communication loss, and board variants?



- **Resource Limits**

  What measurable RAM/Flash, CPU utilization, interrupt latency, and communication throughput limits must be met?
