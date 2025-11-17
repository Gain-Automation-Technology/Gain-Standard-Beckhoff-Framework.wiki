
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD.TcPOU)

# CM_MotorVFD (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Locals](#locals)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class CM_MotorVFD {
        +m_StartFwd() : CM_Motor_Base
        +m_StartRev() : CM_Motor_Base
        +m_Stop() : CM_Motor_Base
        +m_AddHmi() : FB_CM_Base
        +m_Main() : FB_CM_Base
        +p_fActCurrent
        +p_fActSpeed
        +p_fReqRampDown
        +p_fReqRampUp
        +p_fReqSpeed
        +p_itfAlarms
        +p_itfConfig
        +p_itfHardware
        +p_itfStatistics
        +p_bStaReady : CM_Motor_Base
        +p_bStaRunningFwd : CM_Motor_Base
        +p_bStaRunningRev : CM_Motor_Base
        +p_bStaStandstill : CM_Motor_Base
        +p_bAlwManualCtrl : FB_CM_Base
        +p_bStaEnable : FB_CM_Base
        +p_eAlarmState : FB_CM_Base
        +p_itfAlarmCollector : FB_CM_Base
        +p_sInstancePath : FB_Base
        +s_itfConfig : ITF_CM_MotorVFD_Config
        +s_fbConfig : FB_CM_MotorVFD_Config
        +s_itfStatistics : ITF_CM_Motor_Base_Statistics
        +s_fbStatistics : FB_CM_Motor_Base_Statistics
        +s_fbAlarms : FB_CM_MotorVFD_Alarms
        +s_fbHardware : FB_CM_MotorVFD_Hardware
        +s_fReqSpeed : LREAL
        +s_fReqRampUp : LREAL
        +s_fReqRampDown : LREAL
    }

    class CM_Motor_Base {
    }

    CM_MotorVFD --|> CM_Motor_Base : extends

    class ITF_CM_MotorVFD {
        <<interface>>
    }

    CM_MotorVFD ..|> ITF_CM_MotorVFD : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| [m_AddHmi](ITF_Hmi_Base-%28ITF%29-GSBF_Common) | Method | ITF_Hmi_Base | [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common) | Method to add HMI. Returns TRUE if HMI is added. |
| m_Main | Method |  | [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common) | Main method of the FB |
| m_StartFwd | Method |  | [CM_Motor_Base](CM_Motor_Base-%28POU%29-GSBF_Common) | Start moving the motor forward. Returns TRUE when motor is running forward |
| m_StartRev | Method |  | [CM_Motor_Base](CM_Motor_Base-%28POU%29-GSBF_Common) | Start moving the motor in reverse Returns TRUE if motor is running in reverse |
| m_Stop | Method |  | [CM_Motor_Base](CM_Motor_Base-%28POU%29-GSBF_Common) | Stop the motor.  Returns TRUE if motor has stopped. |
| p_bAlwManualCtrl | Property | bool | [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common) | Get 'Allow Manual Control'  status |
| p_bStaEnable | Property | BOOL | [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common) | Get 'Enabled'  status |
| p_bStaReady | Property | BOOL | [CM_Motor_Base](CM_Motor_Base-%28POU%29-GSBF_Common) | Get a BOOLEAN indicating whether the motor is ready or not |
| p_bStaRunningFwd | Property | BOOL | [CM_Motor_Base](CM_Motor_Base-%28POU%29-GSBF_Common) | Get a BOOLEAN indicating whether the motor is moving forward or not |
| p_bStaRunningRev | Property | BOOL | [CM_Motor_Base](CM_Motor_Base-%28POU%29-GSBF_Common) | Get a BOOLEAN indicating whether the motor is moving in reverse or not |
| p_bStaStandstill | Property | BOOL | [CM_Motor_Base](CM_Motor_Base-%28POU%29-GSBF_Common) | Get a BOOLEAN indicating whether the motor is in standstill or not |
| [p_eAlarmState](E_Alarm_Severity-%28DUT%29-GSBF_Common) | Property | E_Alarm_Severity | [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common) | Highest active alarm state |
| p_fActCurrent | Property | LREAL | CM_MotorVFD | Actual speed |
| p_fActSpeed | Property | LREAL | CM_MotorVFD | Actual speed |
| p_fReqRampDown | Property | LREAL | CM_MotorVFD | Ramp up time in seconds from minimum output value to maximum output value |
| p_fReqRampUp | Property | LREAL | CM_MotorVFD | Ramp up time in seconds from minimum output value to maximum output value |
| p_fReqSpeed | Property | LREAL | CM_MotorVFD | Set speed to drive |
| [p_itfAlarmCollector](ITF_AlarmCollector-%28ITF%29-GSBF_Common) | Property | ITF_AlarmCollector | [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common) | Status of the Alarm Collector |
| [p_itfAlarms](ITF_CM_MotorVFD_Alarms-%28ITF%29-GSBF_Common) | Property | ITF_CM_MotorVFD_Alarms | CM_MotorVFD | Gets the interface to the alarms |
| [p_itfConfig](ITF_CM_MotorVFD_Config-%28ITF%29-GSBF_Common) | Property | ITF_CM_MotorVFD_Config | CM_MotorVFD | Gets the interface to the configuration |
| [p_itfHardware](ITF_CM_MotorVFD_Hardware-%28ITF%29-GSBF_Common) | Property | ITF_CM_MotorVFD_Hardware | CM_MotorVFD | Gets the interface to the hardware |
| [p_itfStatistics](ITF_CM_Motor_Base_Statistics-%28ITF%29-GSBF_Common) | Property | ITF_CM_Motor_Base_Statistics | CM_MotorVFD | Gets the interface to the Statistics |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |

## Relationships

### Inheritance/Extension

- Extends: [CM_Motor_Base](CM_Motor_Base-%28POU%29-GSBF_Common)



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_itfConfig` | [ITF_CM_MotorVFD_Config](ITF_CM_MotorVFD_Config-%28ITF%29-GSBF_Common) | Configuration struct as an interface |
| `s_fbConfig` | [FB_CM_MotorVFD_Config](FB_CM_MotorVFD_Config-%28POU%29-GSBF_Common) |  |
| `s_itfStatistics` | [ITF_CM_Motor_Base_Statistics](ITF_CM_Motor_Base_Statistics-%28ITF%29-GSBF_Common) | Statistics |
| `s_fbStatistics` | [FB_CM_Motor_Base_Statistics](FB_CM_Motor_Base_Statistics-%28POU%29-GSBF_Common) |  |
| `s_fbAlarms` | [FB_CM_MotorVFD_Alarms](FB_CM_MotorVFD_Alarms-%28POU%29-GSBF_Common) |  |
| `s_fbHardware` | [FB_CM_MotorVFD_Hardware](FB_CM_MotorVFD_Hardware-%28POU%29-GSBF_Common) |  |
| `s_fReqSpeed` | `LREAL` |  |
| `s_fReqRampUp` | `LREAL` |  |
| `s_fReqRampDown` | `LREAL` |  |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_fActCurrent` | `LREAL` | CM_MotorVFD | Actual speed |
| `p_fActSpeed` | `LREAL` | CM_MotorVFD | Actual speed |
| `p_fReqRampDown` | `LREAL` | CM_MotorVFD | Ramp up time in seconds from minimum output value to maximum output value |
| `p_fReqRampUp` | `LREAL` | CM_MotorVFD | Ramp up time in seconds from minimum output value to maximum output value |
| `p_fReqSpeed` | `LREAL` | CM_MotorVFD | Set speed to drive |
| `p_itfAlarms` | `ITF_CM_MotorVFD_Alarms` | CM_MotorVFD | Gets the interface to the alarms |
| `p_itfConfig` | `ITF_CM_MotorVFD_Config` | CM_MotorVFD | Gets the interface to the configuration |
| `p_itfHardware` | `ITF_CM_MotorVFD_Hardware` | CM_MotorVFD | Gets the interface to the hardware |
| `p_itfStatistics` | `ITF_CM_Motor_Base_Statistics` | CM_MotorVFD | Gets the interface to the Statistics |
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
<summary><strong>m_Stop <em>(inherited from <a href="CM_Motor_Base-%28POU%29-GSBF_Common">CM_Motor_Base</a>)</em></strong></summary>

Stop the motor. 
Returns TRUE if motor has stopped.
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
<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_CM_Base-%28POU%29-GSBF_Common">FB_CM_Base</a>)</em></strong></summary>

Main method of the FB
</details>
