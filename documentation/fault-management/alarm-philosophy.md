# Alarm and Fault Conventions

## 1. Status Indications

| Colour | Classification | Meaning |
|---|---|---|
| Green | Normal | Equipment is operating normally or running. |
| Amber | Warning / Fault | An abnormal condition has been detected that may require operator attention. |
| Red | Alarm / Trip | A critical condition requiring equipment shutdown or operator intervention. |

## 2. System Behaviour

- **Green:** Indicates normal equipment operation.
- **Amber:** Indicates a warning or non-critical abnormal condition. Equipment may continue operating depending on the condition.
- **Red:** Indicates a critical fault or trip condition. Affected equipment may be stopped or prevented from starting.

## 3. General Rules

- Indications will show the current system condition.
- Protective trips will  not be bypassed by operator reset commands.
- Fault reset will not automatically restart equipment.
- Individual equipment documents define the detection, response, and recovery requirements for each condition.

## 4. Scope

These conventions apply throughout the conveyor control system, including motor monitoring, instrumentation diagnostics, conveyor monitoring, and future HMI/SCADA development. 

