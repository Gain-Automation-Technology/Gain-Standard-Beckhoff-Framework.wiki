
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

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
| m_AddHmi | Method | ITF_Hmi_Base | FB_CM_Base | Method to add HMI. Returns TRUE if HMI is added. |
| m_Main | Method |  | FB_CM_Base | Main method of the FB |
| m_StartFwd | Method |  | CM_MotorDol_Base | Start moving the motor forward. Returns TRUE when motor is running forward |
| m_StartRev | Method |  | CM_MotorDol_Base | Start moving the motor in reverse Returns TRUE if motor is running in reverse |
| m_Stop | Method |  | CM_MotorDol_Base | Stop the motor.  Returns TRUE if motor has stopped. |
| p_bAlwManualCtrl | Property |  | FB_CM_Base | Get &#39;Allow Manual Control&#39;  status |
| p_bStaEnable | Property |  | FB_CM_Base | Get &#39;Enabled&#39;  status |
| p_bStaReady | Property |  | CM_MotorDol_Base | Get a BOOLEAN indicating whether the motor is ready or not |
| p_bStaRunningFwd | Property |  | CM_MotorDol_Base | Get a BOOLEAN indicating whether the motor is moving forward or not |
| p_bStaRunningRev | Property |  | CM_MotorDol_Base | Get a BOOLEAN indicating whether the motor is moving in reverse or not |
| p_bStaStandstill | Property |  | CM_MotorDol_Base | Get a BOOLEAN indicating whether the motor is in standstill or not |
| p_eAlarmState | Property |  | FB_CM_Base | Highest active alarm state |
| p_itfAlarmCollector | Property |  | FB_CM_Base | Status of the Alarm Collector |
| p_itfAlarms | Property |  | CM_MotorDol | Gets the interface to the alarms |
| p_itfConfig | Property |  | CM_MotorDol | Gets the interface to the configuration |
| p_itfHardware | Property |  | CM_MotorDol | Gets the interface to the hardware |
| p_itfStatistics | Property |  | CM_MotorDol | Gets the interface to the Statistics |
| p_sInstancePath | Property | = &#39;call&#39;} | FB_Base |  |

## Relationships

### Inheritance/Extension

- Extends: [CM_MotorDol_Base](CM_MotorDol_Base-%28POU%29-GBL)




## Methods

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
<summary><strong>m_Stop <em>(inherited from CM_MotorDol_Base)</em></strong></summary>

Stop the motor. 
Returns TRUE if motor has stopped.
</details>
<details>
<summary><strong>m_AddHmi <em>(inherited from FB_CM_Base)</em></strong> → ITF_Hmi_Base</summary>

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
<summary><strong>m_Main <em>(inherited from FB_CM_Base)</em></strong></summary>

Main method of the FB
</details>
