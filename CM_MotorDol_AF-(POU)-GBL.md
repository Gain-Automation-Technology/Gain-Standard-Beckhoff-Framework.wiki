

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# CM_MotorDol_AF (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol_AnalogPositionFeedback/CM_MotorDol_AF.TcPOU](GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol_AnalogPositionFeedback/CM_MotorDol_AF.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class CM_MotorDol_AF {
        +m_Main()
        +m_MoveToPosition()
        +m_SetPosition()
        +m_Stop()
        +m_StartFwd() : CM_MotorDol_Base
        +m_StartRev() : CM_MotorDol_Base
        +m_AddHmi() : FB_CM_Base
        +p_bStaInPosition
        +p_fStaPosition
        +p_rstConfigAF
        +p_itfAlarms : CM_MotorDol
        +p_itfConfig : CM_MotorDol
        +p_itfHardware : CM_MotorDol
        +p_itfStatistics : CM_MotorDol
        +p_bStaReady : CM_MotorDol_Base
        +p_bStaRunningFwd : CM_MotorDol_Base
        +p_bStaRunningRev : CM_MotorDol_Base
        +p_bStaStandstill : CM_MotorDol_Base
        +p_bAlwManualCtrl : FB_CM_Base
        +p_bStaEnable : FB_CM_Base
        +p_eAlarmState : FB_CM_Base
        +p_itfAlarmCollector : FB_CM_Base
        +p_sInstancePath : FB_Base
        +i_stConfig_AF : ST_CM_MotorDol_AF_Config
        +q_bStaInPosition : BOOL
        +q_fStaPosition : LREAL
    }

    class CM_MotorDol {
    }

    CM_MotorDol_AF --|> CM_MotorDol : extends

    class ITF_CM_MotorDol_AF {
        <<interface>>
    }

    CM_MotorDol_AF ..|> ITF_CM_MotorDol_AF : implements
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| CM_MotorDol_AF | m_Main | Method | Main method of the Control Module |
| CM_MotorDol_AF | m_MoveToPosition | Method | Move the motor to a specific position  Returns TRUE if motor is in requested position |
| CM_MotorDol_AF | m_SetPosition | Method | Set the actual position of the motor. Formula: fOffset = Actual hardware position - i_fActPosition  Returns TRUE if offset is written to the configuration struct. |
| CM_MotorDol_AF | m_Stop | Method | Stop the motor. Returns TRUE if motor has stopped. |
| CM_MotorDol_AF | p_bStaInPosition | Property |  |
| CM_MotorDol_AF | p_fStaPosition | Property |  |
| CM_MotorDol_AF | p_rstConfigAF | Property |  |
| CM_MotorDol_Base | m_StartFwd | Method | Start moving the motor forward. Returns TRUE when motor is running forward |
| CM_MotorDol_Base | m_StartRev | Method | Start moving the motor in reverse Returns TRUE if motor is running in reverse |
| FB_CM_Base | m_AddHmi | Method | Method to add HMI. Returns TRUE if HMI is added. |
| CM_MotorDol | p_itfAlarms | Property |  |
| CM_MotorDol | p_itfConfig | Property |  |
| CM_MotorDol | p_itfHardware | Property |  |
| CM_MotorDol | p_itfStatistics | Property |  |
| CM_MotorDol_Base | p_bStaReady | Property |  |
| CM_MotorDol_Base | p_bStaRunningFwd | Property |  |
| CM_MotorDol_Base | p_bStaRunningRev | Property |  |
| CM_MotorDol_Base | p_bStaStandstill | Property |  |
| FB_CM_Base | p_bAlwManualCtrl | Property |  |
| FB_CM_Base | p_bStaEnable | Property |  |
| FB_CM_Base | p_eAlarmState | Property |  |
| FB_CM_Base | p_itfAlarmCollector | Property |  |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [CM_MotorDol](CM_MotorDol-%28POU%29-GBL)
## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_stConfig_AF` | [ST_CM_MotorDol_AF_Config](ST_CM_MotorDol_AF_Config-%28DUT%29-GBL) | `` | Configuration |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaInPosition` | `BOOL` | `` | Motor is in position (and standing still) |
| `q_fStaPosition` | `LREAL` | `` | Motor position |



## Methods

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
<details>
<summary><strong>m_StartFwd <em>(inherited from CM_MotorDol_Base)</em></strong></summary>

Start moving the motor forward.
Returns TRUE when motor is running forward
</details>
<details>
<summary><strong>m_StartRev <em>(inherited from CM_MotorDol_Base)</em></strong></summary>

Start moving the motor in reverse
Returns TRUE if motor is running in reverse
</details>
<details>
<summary><strong>m_AddHmi <em>(inherited from FB_CM_Base)</em></strong></summary>

Method to add HMI.
Returns TRUE if HMI is added.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfHmi` | `ITF_Hmi_Base` | INPUT |  |
</details>
