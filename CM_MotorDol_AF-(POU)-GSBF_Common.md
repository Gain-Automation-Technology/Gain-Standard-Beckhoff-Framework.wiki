
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol_AnalogPositionFeedback/CM_MotorDol_AF.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol_AnalogPositionFeedback/CM_MotorDol_AF.TcPOU)

# CM_MotorDol_AF (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)- [Locals](#locals)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class CM_MotorDol_AF {
        +m_Main()
        +m_MoveToPosition()
        +m_SetPosition()
        +m_Stop()
        +m_StartFwd() : CM_Motor_Base
        +m_StartRev() : CM_Motor_Base
        +m_AddHmi() : FB_CM_Base
        +p_bStaInPosition
        +p_fStaPosition
        +p_rstConfigAF
        +p_itfAlarms : CM_MotorDol
        +p_itfConfig : CM_MotorDol
        +p_itfHardware : CM_MotorDol
        +p_itfStatistics : CM_MotorDol
        +p_bStaReady : CM_Motor_Base
        +p_bStaRunningFwd : CM_Motor_Base
        +p_bStaRunningRev : CM_Motor_Base
        +p_bStaStandstill : CM_Motor_Base
        +p_bAlwManualCtrl : FB_CM_Base
        +p_bStaEnable : FB_CM_Base
        +p_eAlarmState : FB_CM_Base
        +p_itfAlarmCollector : FB_CM_Base
        +p_sInstancePath : FB_Base
        +i_stConfig_AF : ST_CM_MotorDol_AF_Config
        +q_bStaInPosition : BOOL
        +q_fStaPosition : LREAL
        +s_tonDeltaPosCheck_Interval : TON
        +s_fbAlmNotInPosition : FB_AlarmHandler
        +s_fbAlmFeedbackPosition : FB_AlarmHandler
        +s_fbAlmSoftLimitFwd : FB_AlarmHandler
        +s_fbAlmSoftLimitRev : FB_AlarmHandler
        +s_fDeltaPos : LREAL
        +s_fPrevPosition : LREAL
        +s_bCmdMoveToPosition : BOOL
        +s_fCmdPosition : LREAL
        +s_fActPosition : LREAL
        +s_fbActPosition : FB_AnalogInput
        +s_fSimValActPos : LREAL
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

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| [i_stConfig_AF](ST_CM_MotorDol_AF_Config-%28DUT%29-GSBF_Common) | Input | ST_CM_MotorDol_AF_Config | CM_MotorDol_AF | Configuration |
| [m_AddHmi](ITF_Hmi_Base-%28ITF%29-GSBF_Common) | Method | ITF_Hmi_Base | [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common) | Method to add HMI. Returns TRUE if HMI is added. |
| m_Main | Method |  | CM_MotorDol_AF | Main method of the Control Module |
| m_MoveToPosition | Method |  | CM_MotorDol_AF | Move the motor to a specific position  Returns TRUE if motor is in requested position |
| m_SetPosition | Method |  | CM_MotorDol_AF | Set the actual position of the motor. Formula: fOffset = Actual hardware position - i_fActPosition  Returns TRUE if offset is written to the configuration struct. |
| m_StartFwd | Method |  | [CM_Motor_Base](CM_Motor_Base-%28POU%29-GSBF_Common) | Start moving the motor forward. Returns TRUE when motor is running forward |
| m_StartRev | Method |  | [CM_Motor_Base](CM_Motor_Base-%28POU%29-GSBF_Common) | Start moving the motor in reverse Returns TRUE if motor is running in reverse |
| m_Stop | Method |  | CM_MotorDol_AF | Stop the motor. Returns TRUE if motor has stopped. |
| q_bStaInPosition | Output | BOOL | CM_MotorDol_AF | Motor is in position (and standing still) |
| q_fStaPosition | Output | LREAL | CM_MotorDol_AF | Motor position |
| p_bAlwManualCtrl | Property | bool | [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common) | Get 'Allow Manual Control'  status |
| p_bStaEnable | Property | BOOL | [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common) | Get 'Enabled'  status |
| p_bStaInPosition | Property | BOOL | CM_MotorDol_AF | Property that returns BOOLEAN whether the motor is in position or not |
| p_bStaReady | Property | BOOL | [CM_Motor_Base](CM_Motor_Base-%28POU%29-GSBF_Common) | Get a BOOLEAN indicating whether the motor is ready or not |
| p_bStaRunningFwd | Property | BOOL | [CM_Motor_Base](CM_Motor_Base-%28POU%29-GSBF_Common) | Get a BOOLEAN indicating whether the motor is moving forward or not |
| p_bStaRunningRev | Property | BOOL | [CM_Motor_Base](CM_Motor_Base-%28POU%29-GSBF_Common) | Get a BOOLEAN indicating whether the motor is moving in reverse or not |
| p_bStaStandstill | Property | BOOL | [CM_Motor_Base](CM_Motor_Base-%28POU%29-GSBF_Common) | Get a BOOLEAN indicating whether the motor is in standstill or not |
| [p_eAlarmState](E_Alarm_Severity-%28DUT%29-GSBF_Common) | Property | E_Alarm_Severity | [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common) | Highest active alarm state |
| p_fStaPosition | Property | LREAL | CM_MotorDol_AF | Property that returns LREAL with the position of the motor |
| [p_itfAlarmCollector](ITF_AlarmCollector-%28ITF%29-GSBF_Common) | Property | ITF_AlarmCollector | [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common) | Status of the Alarm Collector |
| [p_itfAlarms](ITF_CM_MotorDol_Alarms-%28ITF%29-GSBF_Common) | Property | ITF_CM_MotorDol_Alarms | [CM_MotorDol](CM_MotorDol-%28POU%29-GSBF_Common) | Gets the interface to the alarms |
| [p_itfConfig](ITF_CM_MotorDol_Config-%28ITF%29-GSBF_Common) | Property | ITF_CM_MotorDol_Config | [CM_MotorDol](CM_MotorDol-%28POU%29-GSBF_Common) | Gets the interface to the configuration |
| [p_itfHardware](ITF_CM_MotorDol_Hardware-%28ITF%29-GSBF_Common) | Property | ITF_CM_MotorDol_Hardware | [CM_MotorDol](CM_MotorDol-%28POU%29-GSBF_Common) | Gets the interface to the hardware |
| [p_itfStatistics](ITF_CM_Motor_Base_Statistics-%28ITF%29-GSBF_Common) | Property | ITF_CM_Motor_Base_Statistics | [CM_MotorDol](CM_MotorDol-%28POU%29-GSBF_Common) | Gets the interface to the Statistics |
| [p_rstConfigAF](ST_CM_MotorDol_AF_Config-%28DUT%29-GSBF_Common) | Property | REFERENCE TO ST_CM_MotorDol_AF_Config | CM_MotorDol_AF | Property that returns reference to the motors configuration (ST_CM_MotorDol_AF_Config) |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |

## Relationships

### Inheritance/Extension

- Extends: [CM_MotorDol](CM_MotorDol-%28POU%29-GSBF_Common)
## Inputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_stConfig_AF` | [ST_CM_MotorDol_AF_Config](ST_CM_MotorDol_AF_Config-%28DUT%29-GSBF_Common) | Configuration |

## Outputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `q_bStaInPosition` | `BOOL` | Motor is in position (and standing still) |
| `q_fStaPosition` | `LREAL` | Motor position |


## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_tonDeltaPosCheck_Interval` | `TON` | timers and timer values |
| `s_fbAlmNotInPosition` | [FB_AlarmHandler](FB_AlarmHandler-%28POU%29-GSBF_Common) |  |
| `s_fbAlmFeedbackPosition` | [FB_AlarmHandler](FB_AlarmHandler-%28POU%29-GSBF_Common) |  |
| `s_fbAlmSoftLimitFwd` | [FB_AlarmHandler](FB_AlarmHandler-%28POU%29-GSBF_Common) |  |
| `s_fbAlmSoftLimitRev` | [FB_AlarmHandler](FB_AlarmHandler-%28POU%29-GSBF_Common) |  |
| `s_fDeltaPos` | `LREAL` | Values |
| `s_fPrevPosition` | `LREAL` |  |
| `s_bCmdMoveToPosition` | `BOOL` | Commands |
| `s_fCmdPosition` | `LREAL` |  |
| `s_fActPosition` | `LREAL` | Statusses |
| `s_fbActPosition` | [FB_AnalogInput](FB_AnalogInput-%28POU%29-GSBF_Common) | Actual position of the motor |
| `s_fSimValActPos` | `LREAL` | Simulated actual position |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bStaInPosition` | `BOOL` | CM_MotorDol_AF | Property that returns BOOLEAN whether the motor is in position or not |
| `p_fStaPosition` | `LREAL` | CM_MotorDol_AF | Property that returns LREAL with the position of the motor |
| `p_rstConfigAF` | `REFERENCE TO ST_CM_MotorDol_AF_Config` | CM_MotorDol_AF | Property that returns reference to the motors configuration (ST_CM_MotorDol_AF_Config) |
| `p_itfAlarms` | `ITF_CM_MotorDol_Alarms` | CM_MotorDol | Gets the interface to the alarms |
| `p_itfConfig` | `ITF_CM_MotorDol_Config` | CM_MotorDol | Gets the interface to the configuration |
| `p_itfHardware` | `ITF_CM_MotorDol_Hardware` | CM_MotorDol | Gets the interface to the hardware |
| `p_itfStatistics` | `ITF_CM_Motor_Base_Statistics` | CM_MotorDol | Gets the interface to the Statistics |
| `p_bStaReady` | `BOOL` | CM_Motor_Base | Get a BOOLEAN indicating whether the motor is ready or not |
| `p_bStaRunningFwd` | `BOOL` | CM_Motor_Base | Get a BOOLEAN indicating whether the motor is moving forward or not |
| `p_bStaRunningRev` | `BOOL` | CM_Motor_Base | Get a BOOLEAN indicating whether the motor is moving in reverse or not |
| `p_bStaStandstill` | `BOOL` | CM_Motor_Base | Get a BOOLEAN indicating whether the motor is in standstill or not |
| `p_bAlwManualCtrl` | `bool` | FB_CM_Base | Get 'Allow Manual Control'  status |
| `p_bStaEnable` | `BOOL` | FB_CM_Base | Get 'Enabled'  status |
| `p_eAlarmState` | `E_Alarm_Severity` | FB_CM_Base | Highest active alarm state |
| `p_itfAlarmCollector` | `ITF_AlarmCollector` | FB_CM_Base | Status of the Alarm Collector |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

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
<summary><strong>m_StartFwd <em>(inherited from <a href="CM_Motor_Base-%28POU%29-GSBF_Common">CM_Motor_Base</a>)</em></strong></summary>

Start moving the motor forward.
Returns TRUE when motor is running forward
</details>
<details>
<summary><strong>m_StartRev <em>(inherited from <a href="CM_Motor_Base-%28POU%29-GSBF_Common">CM_Motor_Base</a>)</em></strong></summary>

Start moving the motor in reverse
Returns TRUE if motor is running in reverse
</details>
<details>
<summary><strong>m_AddHmi <em>(inherited from <a href="FB_CM_Base-%28POU%29-GSBF_Common">FB_CM_Base</a>)</em></strong> → <a href="ITF_Hmi_Base-%28ITF%29-GSBF_Common">ITF_Hmi_Base</a></summary>

Method to add HMI.
Returns TRUE if HMI is added.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfHmi` | `ITF_Hmi_Base` | INPUT |  |
#### Returns
**ITF_Hmi_Base**
</details>
