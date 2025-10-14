# CM_ServoEL72XX (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_ServoEL72xx/CM_ServoEL72XX.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/CM_ServoEL72xx/CM_ServoEL72XX.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class CM_ServoEL72XX {
        +m_Main()
        +m_AddHmi(): BOOL
    }

    class CM_Servo_Base {
    }

    CM_ServoEL72XX --|> CM_Servo_Base : extends
```

## Relationships

### Inheritance/Extension

- Extends: [CM_Servo_Base](CM_Servo_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: —
# !


## Methods

<details>
<summary><strong>_m_Alarms</strong></summary>

Handle alarms

</details>

<details>
<summary><strong>_m_BrakeControl</strong></summary>

Control of the brake, request to lock or unlock. 
Uses the Beckhoff library function FB_EcCoESdoWrite

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bExecute` | `BOOL` | INPUT |  |
| `i_bReqLock` | `BOOL` | INPUT |  |
| `i_bReqUnlock` | `BOOL` | INPUT |  |

</details>

<details>
<summary><strong>m_Main</strong></summary>

Main method implementation

</details>

