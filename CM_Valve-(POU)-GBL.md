

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# CM_Valve (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Valve/CM_Valve/CM_Valve.TcPOU](GBL/POUs/4_Control_Modules/Valve/CM_Valve/CM_Valve.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class CM_Valve {
        +m_Off() : CM_Valve_Base
        +m_On() : CM_Valve_Base
        +m_Release() : CM_Valve_Base
        +m_AddHmi() : FB_CM_Base
        +m_Main() : FB_CM_Base
        +p_itfAlarms
        +p_itfConfig
        +p_itfHardware
        +p_itfStatistics
        +p_bStaPosOff : CM_Valve_Base
        +p_bStaPosOn : CM_Valve_Base
        +p_bStaPosReleased : CM_Valve_Base
        +p_bAlwManualCtrl : FB_CM_Base
        +p_bStaEnable : FB_CM_Base
        +p_eAlarmState : FB_CM_Base
        +p_itfAlarmCollector : FB_CM_Base
        +p_sInstancePath : FB_Base
    }

    class CM_Valve_Base {
    }

    CM_Valve --|> CM_Valve_Base : extends

    class ITF_CM_Valve {
        <<interface>>
    }

    CM_Valve ..|> ITF_CM_Valve : implements
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| CM_Valve | p_itfAlarms | Property |  |
| CM_Valve | p_itfConfig | Property |  |
| CM_Valve | p_itfHardware | Property |  |
| CM_Valve | p_itfStatistics | Property |  |
| CM_Valve_Base | m_Off | Method | Switch the valve off.  Returns TRUE if Valvue is in OFF position |
| CM_Valve_Base | m_On | Method | Switch the valve on.  Returns TRUE IF Valvue is in ON position. |
| CM_Valve_Base | m_Release | Method | Release the valve, the commands s_bCmdOn and s_bCmdOff will both be set to FALSE.   Returns TRUE if valve is in released or unknown position |
| FB_CM_Base | m_AddHmi | Method | Method to add HMI. Returns TRUE if HMI is added. |
| FB_CM_Base | m_Main | Method | Main method of the FB |
| CM_Valve_Base | p_bStaPosOff | Property |  |
| CM_Valve_Base | p_bStaPosOn | Property |  |
| CM_Valve_Base | p_bStaPosReleased | Property |  |
| FB_CM_Base | p_bAlwManualCtrl | Property |  |
| FB_CM_Base | p_bStaEnable | Property |  |
| FB_CM_Base | p_eAlarmState | Property |  |
| FB_CM_Base | p_itfAlarmCollector | Property |  |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [CM_Valve_Base](CM_Valve_Base-%28POU%29-GBL)




## Methods

<details>
<summary><strong>m_Off <em>(inherited from CM_Valve_Base)</em></strong></summary>

Switch the valve off. 
Returns TRUE if Valvue is in OFF position
</details>
<details>
<summary><strong>m_On <em>(inherited from CM_Valve_Base)</em></strong></summary>

Switch the valve on. 
Returns TRUE IF Valvue is in ON position.
</details>
<details>
<summary><strong>m_Release <em>(inherited from CM_Valve_Base)</em></strong></summary>

Release the valve, the commands s_bCmdOn and s_bCmdOff will both be set to FALSE. 
 Returns TRUE if valve is in released or unknown position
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
