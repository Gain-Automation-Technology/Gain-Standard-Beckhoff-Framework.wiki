

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# CM_MotorDol (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/CM_MotorDol.TcPOU](GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/CM_MotorDol.TcPOU)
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

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| CM_MotorDol | p_itfAlarms | Property |  |
| CM_MotorDol | p_itfConfig | Property |  |
| CM_MotorDol | p_itfHardware | Property |  |
| CM_MotorDol | p_itfStatistics | Property |  |
| CM_MotorDol_Base | m_StartFwd | Method | Start moving the motor forward. Returns TRUE when motor is running forward |
| CM_MotorDol_Base | m_StartRev | Method | Start moving the motor in reverse Returns TRUE if motor is running in reverse |
| CM_MotorDol_Base | m_Stop | Method | Stop the motor.  Returns TRUE if motor has stopped. |
| FB_CM_Base | m_AddHmi | Method | Method to add HMI. Returns TRUE if HMI is added. |
| FB_CM_Base | m_Main | Method | Main method of the FB |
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
<summary><strong>m_AddHmi <em>(inherited from FB_CM_Base)</em></strong></summary>

Method to add HMI.
Returns TRUE if HMI is added.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfHmi` | `ITF_Hmi_Base` | INPUT |  |
</details>
<details>
<summary><strong>m_Main <em>(inherited from FB_CM_Base)</em></strong></summary>

Main method of the FB
</details>
