
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_Motor_Base/CM_Motor_Base.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_Motor_Base/CM_Motor_Base.TcPOU)

# CM_Motor_Base (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Locals](#locals)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class CM_Motor_Base {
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
        +s_itfConfig_Base : ITF_CM_Motor_Base_Config
        +s_fbConfig_Base : FB_CM_Motor_Base_Config
        +s_itfStatistics_Base : ITF_CM_Motor_Base_Statistics
        +s_fbStatistics_Base : FB_CM_Motor_Base_Statistics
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

    CM_Motor_Base --|> FB_CM_Base : extends

    class ITF_CM_Motor_Base {
        <<interface>>
    }

    CM_Motor_Base ..|> ITF_CM_Motor_Base : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| [m_AddHmi](ITF_Hmi_Base-%28ITF%29-GSBF_Common) | Method | ITF_Hmi_Base | [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common) | Method to add HMI. Returns TRUE if HMI is added. |
| m_Main | Method |  | [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common) | Main method of the FB |
| m_StartFwd | Method |  | CM_Motor_Base | Start moving the motor forward. Returns TRUE when motor is running forward |
| m_StartRev | Method |  | CM_Motor_Base | Start moving the motor in reverse Returns TRUE if motor is running in reverse |
| m_Stop | Method |  | CM_Motor_Base | Stop the motor.  Returns TRUE if motor has stopped. |
| p_bAlwManualCtrl | Property | bool | [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common) | Get 'Allow Manual Control'  status |
| p_bStaEnable | Property | BOOL | [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common) | Get 'Enabled'  status |
| p_bStaReady | Property | BOOL | CM_Motor_Base | Get a BOOLEAN indicating whether the motor is ready or not |
| p_bStaRunningFwd | Property | BOOL | CM_Motor_Base | Get a BOOLEAN indicating whether the motor is moving forward or not |
| p_bStaRunningRev | Property | BOOL | CM_Motor_Base | Get a BOOLEAN indicating whether the motor is moving in reverse or not |
| p_bStaStandstill | Property | BOOL | CM_Motor_Base | Get a BOOLEAN indicating whether the motor is in standstill or not |
| [p_eAlarmState](E_Alarm_Severity-%28DUT%29-GSBF_Common) | Property | E_Alarm_Severity | [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common) | Highest active alarm state |
| [p_itfAlarmCollector](ITF_AlarmCollector-%28ITF%29-GSBF_Common) | Property | ITF_AlarmCollector | [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common) | Status of the Alarm Collector |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common)



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_itfConfig_Base` | [ITF_CM_Motor_Base_Config](ITF_CM_Motor_Base_Config-%28ITF%29-GSBF_Common) | Configuration struct as an interface |
| `s_fbConfig_Base` | [FB_CM_Motor_Base_Config](FB_CM_Motor_Base_Config-%28POU%29-GSBF_Common) |  |
| `s_itfStatistics_Base` | [ITF_CM_Motor_Base_Statistics](ITF_CM_Motor_Base_Statistics-%28ITF%29-GSBF_Common) | Statistics |
| `s_fbStatistics_Base` | [FB_CM_Motor_Base_Statistics](FB_CM_Motor_Base_Statistics-%28POU%29-GSBF_Common) |  |
| `s_tofForwardBusy` | `TOF` | Delay before starting Reverse direction |
| `s_tofReverseBusy` | `TOF` | Delay before starting Forward direction |
| `s_tonStartDelayFwd` | `TON` | Delay before starting Fwd |
| `s_tonStartDelayRev` | `TON` | Delay before starting Rev |
| `s_tonOutputStartDelay` | `TON` | Delay on at output signal 'start' |
| `s_bCmdFwd` | `BOOL` | Commands |
| `s_bCmdRev` | `BOOL` |  |
| `s_bCmdOutput_Start` | `BOOL` | Command to set the output 'Start' to true |
| `s_bCmdOutput_Fwd` | `BOOL` | Command to set the output 'Forward' to true |
| `s_bCmdOutput_Rev` | `BOOL` | Command to set the output 'Reverse' to true |
| `s_bStaReady` | `BOOL` | Statusses |
| `s_bStaRunningFwd` | `BOOL` |  |
| `s_bStaRunningRev` | `BOOL` |  |
| `s_bStaStandstill` | `BOOL` |  |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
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
