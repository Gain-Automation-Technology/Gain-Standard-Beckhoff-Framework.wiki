
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol_Base/CM_MotorDol_Base.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol_Base/CM_MotorDol_Base.TcPOU)

# CM_MotorDol_Base (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class CM_MotorDol_Base {
        +m_StartFwd()
        +m_StartRev()
        +m_Stop()
        +m_AddHmi() : FB_CM_Base
        +m_Main() : FB_CM_Base
        +p_bStaReady
        +p_bStaRunningFwd
        +p_bStaRunningRev
        +p_bStaStandstill
        +p_bAlwManualCtrl : FB_CM_Base
        +p_bStaEnable : FB_CM_Base
        +p_eAlarmState : FB_CM_Base
        +p_itfAlarmCollector : FB_CM_Base
        +p_sInstancePath : FB_Base
        +s_itfConfig_Base : ITF_CM_MotorDol_Base_Config
        +s_fbConfig_Base : FB_CM_MotorDol_Base_Config
        +s_itfStatistics_Base : ITF_CM_MotorDol_Base_Statistics
        +s_fbStatistics_Base : FB_CM_MotorDol_Base_Statistics
        +s_tofForwardBusy : TOF
        +s_tofReverseBusy : TOF
        +s_tonStartDelayFwd : TON
        +s_tonStartDelayRev : TON
        +s_tonOutputStartDelay : TON
        +s_bCmdFwd : BOOL
        +s_bCmdRev : BOOL
        +s_bCmdOutput_Start : BOOL
        +s_bCmdOutput_Fwd : BOOL
        +s_bCmdOutput_Rev : BOOL
        +s_bStaReady : BOOL
        +s_bStaRunningFwd : BOOL
        +s_bStaRunningRev : BOOL
        +s_bStaStandstill : BOOL
    }

    class FB_CM_Base {
    }

    CM_MotorDol_Base --|> FB_CM_Base : extends

    class ITF_CM_MotorDol_Base {
        <<interface>>
    }

    CM_MotorDol_Base ..|> ITF_CM_MotorDol_Base : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| [m_AddHmi](ITF_Hmi_Base-%28ITF%29-GBL) | Method | ITF_Hmi_Base | [FB_CM_Base](FB_CM_Base-%28POU%29-GBL) | Method to add HMI. Returns TRUE if HMI is added. |
| m_Main | Method |  | [FB_CM_Base](FB_CM_Base-%28POU%29-GBL) | Main method of the FB |
| m_StartFwd | Method |  | CM_MotorDol_Base | Start moving the motor forward. Returns TRUE when motor is running forward |
| m_StartRev | Method |  | CM_MotorDol_Base | Start moving the motor in reverse Returns TRUE if motor is running in reverse |
| m_Stop | Method |  | CM_MotorDol_Base | Stop the motor.  Returns TRUE if motor has stopped. |
| p_bAlwManualCtrl | Property | bool | [FB_CM_Base](FB_CM_Base-%28POU%29-GBL) | Get 'Allow Manual Control'  status |
| p_bStaEnable | Property | BOOL | [FB_CM_Base](FB_CM_Base-%28POU%29-GBL) | Get 'Enabled'  status |
| p_bStaReady | Property | BOOL | CM_MotorDol_Base | Get a BOOLEAN indicating whether the motor is ready or not |
| p_bStaRunningFwd | Property | BOOL | CM_MotorDol_Base | Get a BOOLEAN indicating whether the motor is moving forward or not |
| p_bStaRunningRev | Property | BOOL | CM_MotorDol_Base | Get a BOOLEAN indicating whether the motor is moving in reverse or not |
| p_bStaStandstill | Property | BOOL | CM_MotorDol_Base | Get a BOOLEAN indicating whether the motor is in standstill or not |
| [p_eAlarmState](E_Alarm_Severity-%28DUT%29-GBL) | Property | E_Alarm_Severity | [FB_CM_Base](FB_CM_Base-%28POU%29-GBL) | Highest active alarm state |
| [p_itfAlarmCollector](ITF_AlarmCollector-%28ITF%29-GBL) | Property | ITF_AlarmCollector | [FB_CM_Base](FB_CM_Base-%28POU%29-GBL) | Status of the Alarm Collector |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GBL) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Base](FB_CM_Base-%28POU%29-GBL)




## Methods

<details>
<summary><strong>m_StartFwd</strong></summary>

Start moving the motor forward.
Returns TRUE when motor is running forward
</details>
<details>
<summary><strong>m_StartRev</strong></summary>

Start moving the motor in reverse
Returns TRUE if motor is running in reverse
</details>
<details>
<summary><strong>m_Stop</strong></summary>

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
