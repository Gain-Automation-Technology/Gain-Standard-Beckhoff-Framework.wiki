
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/CM_MotorDol.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/CM_MotorDol.TcPOU)

# CM_MotorDol (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class CM_MotorDol {
        +m_StartFwd() : CM_MotorDol_Base
        +m_StartRev() : CM_MotorDol_Base
        +m_Stop() : CM_MotorDol_Base
        +m_AddHmi() : FB_CM_Base
        +m_Main() : FB_CM_Base
        +p_itfAlarms
        +p_itfConfig
        +p_itfHardware
        +p_itfStatistics
        +p_bStaReady : CM_MotorDol_Base
        +p_bStaRunningFwd : CM_MotorDol_Base
        +p_bStaRunningRev : CM_MotorDol_Base
        +p_bStaStandstill : CM_MotorDol_Base
        +p_bAlwManualCtrl : FB_CM_Base
        +p_bStaEnable : FB_CM_Base
        +p_eAlarmState : FB_CM_Base
        +p_itfAlarmCollector : FB_CM_Base
        +p_sInstancePath : FB_Base
        +s_itfConfig : ITF_CM_MotorDol_Config
        +s_fbConfig : FB_CM_MotorDol_Config
        +s_itfStatistics : ITF_CM_MotorDol_Base_Statistics
        +s_fbStatistics : FB_CM_MotorDol_Base_Statistics
        +s_fbAlarms : FB_CM_MotorDol_Alarms
        +s_fbHardware : FB_CM_MotorDol_Hardware
    }

    class CM_MotorDol_Base {
    }

    CM_MotorDol --|> CM_MotorDol_Base : extends

    class ITF_CM_MotorDol {
        <<interface>>
    }

    CM_MotorDol ..|> ITF_CM_MotorDol : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| [m_AddHmi](ITF_Hmi_Base-%28ITF%29-GBL) | Method | ITF_Hmi_Base | [FB_CM_Base](FB_CM_Base-%28POU%29-GBL) | Method to add HMI. Returns TRUE if HMI is added. |
| m_Main | Method |  | [FB_CM_Base](FB_CM_Base-%28POU%29-GBL) | Main method of the FB |
| m_StartFwd | Method |  | [CM_MotorDol_Base](CM_MotorDol_Base-%28POU%29-GBL) | Start moving the motor forward. Returns TRUE when motor is running forward |
| m_StartRev | Method |  | [CM_MotorDol_Base](CM_MotorDol_Base-%28POU%29-GBL) | Start moving the motor in reverse Returns TRUE if motor is running in reverse |
| m_Stop | Method |  | [CM_MotorDol_Base](CM_MotorDol_Base-%28POU%29-GBL) | Stop the motor.  Returns TRUE if motor has stopped. |
| p_bAlwManualCtrl | Property | bool | [FB_CM_Base](FB_CM_Base-%28POU%29-GBL) | Get 'Allow Manual Control'  status |
| p_bStaEnable | Property | BOOL | [FB_CM_Base](FB_CM_Base-%28POU%29-GBL) | Get 'Enabled'  status |
| p_bStaReady | Property | BOOL | [CM_MotorDol_Base](CM_MotorDol_Base-%28POU%29-GBL) | Get a BOOLEAN indicating whether the motor is ready or not |
| p_bStaRunningFwd | Property | BOOL | [CM_MotorDol_Base](CM_MotorDol_Base-%28POU%29-GBL) | Get a BOOLEAN indicating whether the motor is moving forward or not |
| p_bStaRunningRev | Property | BOOL | [CM_MotorDol_Base](CM_MotorDol_Base-%28POU%29-GBL) | Get a BOOLEAN indicating whether the motor is moving in reverse or not |
| p_bStaStandstill | Property | BOOL | [CM_MotorDol_Base](CM_MotorDol_Base-%28POU%29-GBL) | Get a BOOLEAN indicating whether the motor is in standstill or not |
| [p_eAlarmState](E_Alarm_Severity-%28DUT%29-GBL) | Property | E_Alarm_Severity | [FB_CM_Base](FB_CM_Base-%28POU%29-GBL) | Highest active alarm state |
| [p_itfAlarmCollector](ITF_AlarmCollector-%28ITF%29-GBL) | Property | ITF_AlarmCollector | [FB_CM_Base](FB_CM_Base-%28POU%29-GBL) | Status of the Alarm Collector |
| [p_itfAlarms](ITF_CM_MotorDol_Alarms-%28ITF%29-GBL) | Property | ITF_CM_MotorDol_Alarms | CM_MotorDol | Gets the interface to the alarms |
| [p_itfConfig](ITF_CM_MotorDol_Config-%28ITF%29-GBL) | Property | ITF_CM_MotorDol_Config | CM_MotorDol | Gets the interface to the configuration |
| [p_itfHardware](ITF_CM_MotorDol_Hardware-%28ITF%29-GBL) | Property | ITF_CM_MotorDol_Hardware | CM_MotorDol | Gets the interface to the hardware |
| [p_itfStatistics](ITF_CM_MotorDol_Base_Statistics-%28ITF%29-GBL) | Property | ITF_CM_MotorDol_Base_Statistics | CM_MotorDol | Gets the interface to the Statistics |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GBL) |  |

## Relationships

### Inheritance/Extension

- Extends: [CM_MotorDol_Base](CM_MotorDol_Base-%28POU%29-GBL)




## Methods

<details>
<summary><strong>m_StartFwd <em>(inherited from <a href="CM_MotorDol_Base-%28POU%29-GBL">CM_MotorDol_Base</a>)</em></strong></summary>

Start moving the motor forward.
Returns TRUE when motor is running forward
</details>
<details>
<summary><strong>m_StartRev <em>(inherited from <a href="CM_MotorDol_Base-%28POU%29-GBL">CM_MotorDol_Base</a>)</em></strong></summary>

Start moving the motor in reverse
Returns TRUE if motor is running in reverse
</details>
<details>
<summary><strong>m_Stop <em>(inherited from <a href="CM_MotorDol_Base-%28POU%29-GBL">CM_MotorDol_Base</a>)</em></strong></summary>

Stop the motor. 
Returns TRUE if motor has stopped.
</details>
<details>
<summary><strong>m_AddHmi <em>(inherited from <a href="FB_CM_Base-%28POU%29-GBL">FB_CM_Base</a>)</em></strong> → <a href="ITF_Hmi_Base-%28ITF%29-GBL">ITF_Hmi_Base</a></summary>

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
<summary><strong>m_Main <em>(inherited from <a href="FB_CM_Base-%28POU%29-GBL">FB_CM_Base</a>)</em></strong></summary>

Main method of the FB
</details>
