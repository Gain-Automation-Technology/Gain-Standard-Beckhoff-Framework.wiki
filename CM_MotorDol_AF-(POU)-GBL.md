# CM_MotorDol_AF (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorDol_AnalogPositionFeedback/CM_MotorDol_AF.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorDol_AnalogPositionFeedback/CM_MotorDol_AF.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Locals](#locals)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class CM_MotorDol_AF {
        +i_stConfig_AF: ST_CM_MotorDol_AF_Config
        +q_bStaInPosition: BOOL
        +q_fStaPosition: LREAL
        +m_Main()
        +m_MoveToPosition()
        +m_SetPosition()
        +m_Stop()
        +m_AddHmi(): BOOL
        +p_bStaInPosition
        +p_fStaPosition
        +p_rstConfigAF
    }

    class CM_MotorDol {
    }

    CM_MotorDol_AF --|> CM_MotorDol : extends

    class ITF_CM_MotorDol_AF {
        <<interface>>
    }

    CM_MotorDol_AF ..|> ITF_CM_MotorDol_AF : implements
```

## Relationships

### Inheritance/Extension

- Extends: [CM_MotorDol](CM_MotorDol-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_MotorDol_AF`

## Related Components

This POU uses the following components:- `FB_AlarmHandler`- `FB_AnalogInput`- `ST_CM_MotorDol_AF_Config`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_stConfig_AF` |[ST_CM_MotorDol_AF_Config](ST_CM_MotorDol_AF_Config-%28DUT%29-GBL)| `` | Configuration |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaInPosition` |`BOOL`| `` | Motor is in position (and standing still) |
| `q_fStaPosition` |`LREAL`| `` | Motor position |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_tonDeltaPosCheck_Interval` |`TON`| `` | timers and timer values |
| `s_fbAlmNotInPosition` |`FB_AlarmHandler`| `` |  |
| `s_fbAlmFeedbackPosition` |`FB_AlarmHandler`| `` |  |
| `s_fbAlmSoftLimitFwd` |`FB_AlarmHandler`| `` |  |
| `s_fbAlmSoftLimitRev` |`FB_AlarmHandler`| `` |  |
| `s_fDeltaPos` |`LREAL`| `` | Values |
| `s_fPrevPosition` |`LREAL`| `` |  |
| `s_bCmdMoveToPosition` |`BOOL`| `` | Commands |
| `s_fCmdPosition` |`LREAL`| `` |  |
| `s_fActPosition` |`LREAL`| `` | Statusses |
| `s_fbActPosition` |`FB_AnalogInput`| `` | Actual position of the motor |
| `s_fSimValActPos` |`LREAL`| `` | Simulated actual position |


## Methods

<details>
<summary><strong>_m_Alarms</strong></summary>

Monitor alarm conditions

</details>

<details>
<summary><strong>_m_Inputs</strong></summary>

Read hardware and module inputs. If applicable, apply filtering, scaling and/or conversion to local variables.

</details>

<details>
<summary><strong>_m_Logic</strong></summary>

Handle the internal logic of the control module.

</details>

<details>
<summary><strong>_m_MoveToPos</strong></summary>

Move the motor to a specific position

</details>

<details>
<summary><strong>_m_Outputs</strong></summary>

Set hardware and module outputs.

</details>

<details>
<summary><strong>m_Main</strong></summary>

Main method of the Control Module

</details>

<details>
<summary><strong>m_MoveToPosition</strong></summary>

Move the motor to a specific position 
Returns TRUE if motor is in requested position

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_fPosition` | `LREAL` | INPUT |  |

</details>

<details>
<summary><strong>m_SetPosition</strong></summary>

Set the actual position of the motor.
Formula: fOffset = Actual hardware position - i_fActPosition 
Returns TRUE if offset is written to the configuration struct.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_fActPosition` | `LREAL` | INPUT |  |

</details>

<details>
<summary><strong>m_Stop</strong></summary>

Stop the motor.
Returns TRUE if motor has stopped.

</details>

## Properties

<details>
<summary><strong>p_bStaInPosition</strong></summary>

```st
PROPERTY p_bStaInPosition
```

</details>

<details>
<summary><strong>p_fStaPosition</strong></summary>

```st
PROPERTY p_fStaPosition
```

</details>

<details>
<summary><strong>p_rstConfigAF</strong></summary>

```st
PROPERTY p_rstConfigAF
```

</details>

