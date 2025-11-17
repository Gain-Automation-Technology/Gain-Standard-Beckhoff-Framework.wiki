
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve_Base/CM_Valve_Base.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve_Base/CM_Valve_Base.TcPOU)

# CM_Valve_Base (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Locals](#locals)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class CM_Valve_Base {
        +m_Off()
        +m_On()
        +m_Release()
        +m_AddHmi() : FB_CM_Base
        +m_Main() : FB_CM_Base
        +p_bStaPosOff
        +p_bStaPosOn
        +p_bStaPosReleased
        +p_bAlwManualCtrl : FB_CM_Base
        +p_bStaEnable : FB_CM_Base
        +p_eAlarmState : FB_CM_Base
        +p_itfAlarmCollector : FB_CM_Base
        +p_sInstancePath : FB_Base
        +s_itfConfig_Base : ITF_CM_Valve_Base_Config
        +s_fbConfig_Base : FB_CM_Valve_Base_Config
        +s_itfStatistics_Base : ITF_CM_Valve_Base_Statistics
        +s_fbStatistics_Base : FB_CM_Valve_Base_Statistics
        +s_bStaOn : BOOL
        +s_bStaOff : BOOL
        +s_bStaReleased : BOOL
        +s_bCmdOn : BOOL
        +s_bCmdOff : BOOL
        +s_bCmdOutput_On : BOOL
        +s_bCmdOutput_Off : BOOL
        +s_tonBiStableDelayOn : TON
        +s_tonBiStableDelayOff : TON
    }

    class FB_CM_Base {
    }

    CM_Valve_Base --|> FB_CM_Base : extends

    class ITF_CM_Valve_Base {
        <<interface>>
    }

    CM_Valve_Base ..|> ITF_CM_Valve_Base : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| [m_AddHmi](ITF_Hmi_Base-%28ITF%29-GSBF_Common) | Method | ITF_Hmi_Base | [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common) | Method to add HMI. Returns TRUE if HMI is added. |
| m_Main | Method |  | [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common) | Main method of the FB |
| m_Off | Method |  | CM_Valve_Base | Switch the valve off.  Returns TRUE if Valvue is in OFF position |
| m_On | Method |  | CM_Valve_Base | Switch the valve on.  Returns TRUE IF Valvue is in ON position. |
| m_Release | Method |  | CM_Valve_Base | Release the valve, the commands s_bCmdOn and s_bCmdOff will both be set to FALSE.   Returns TRUE if valve is in released or unknown position |
| p_bAlwManualCtrl | Property | bool | [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common) | Get 'Allow Manual Control'  status |
| p_bStaEnable | Property | BOOL | [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common) | Get 'Enabled'  status |
| p_bStaPosOff | Property | BOOL | CM_Valve_Base | Get the status of the valve when in OFF position. Returns TRUE when valve in OFF position, return FALSE when valve is not in OFF Position |
| p_bStaPosOn | Property | BOOL | CM_Valve_Base | Get the status of the valve when in ON position. Returns TRUE when valve in ON position, return FALSE when valve is not in ON Position |
| p_bStaPosReleased | Property | BOOL | CM_Valve_Base | Get the status of the valve when released. Returns TRUE when valve is released, return FALSE when valve is not released |
| [p_eAlarmState](E_Alarm_Severity-%28DUT%29-GSBF_Common) | Property | E_Alarm_Severity | [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common) | Highest active alarm state |
| [p_itfAlarmCollector](ITF_AlarmCollector-%28ITF%29-GSBF_Common) | Property | ITF_AlarmCollector | [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common) | Status of the Alarm Collector |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Base](FB_CM_Base-%28POU%29-GSBF_Common)



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_itfConfig_Base` | [ITF_CM_Valve_Base_Config](ITF_CM_Valve_Base_Config-%28ITF%29-GSBF_Common) | Configuration struct as an interface |
| `s_fbConfig_Base` | [FB_CM_Valve_Base_Config](FB_CM_Valve_Base_Config-%28POU%29-GSBF_Common) |  |
| `s_itfStatistics_Base` | [ITF_CM_Valve_Base_Statistics](ITF_CM_Valve_Base_Statistics-%28ITF%29-GSBF_Common) | Statistics |
| `s_fbStatistics_Base` | [FB_CM_Valve_Base_Statistics](FB_CM_Valve_Base_Statistics-%28POU%29-GSBF_Common) |  |
| `s_bStaOn` | `BOOL` | Valve in ON position |
| `s_bStaOff` | `BOOL` | Valve in OFF position |
| `s_bStaReleased` | `BOOL` | Valve in released/unknown position |
| `s_bCmdOn` | `BOOL` | Command to go to ON position |
| `s_bCmdOff` | `BOOL` | Command to go to OFF position |
| `s_bCmdOutput_On` | `BOOL` | Command to set the output to ON state |
| `s_bCmdOutput_Off` | `BOOL` | Command to set the output to OFF state |
| `s_tonBiStableDelayOn` | `TON` | Timer for bi stable output delay ON |
| `s_tonBiStableDelayOff` | `TON` | Timer for bi stable output delay OFF |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bStaPosOff` | `BOOL` | CM_Valve_Base | Get the status of the valve when in OFF position. Returns TRUE when valve in OFF position, return FALSE when valve is not in OFF Position |
| `p_bStaPosOn` | `BOOL` | CM_Valve_Base | Get the status of the valve when in ON position. Returns TRUE when valve in ON position, return FALSE when valve is not in ON Position |
| `p_bStaPosReleased` | `BOOL` | CM_Valve_Base | Get the status of the valve when released. Returns TRUE when valve is released, return FALSE when valve is not released |
| `p_bAlwManualCtrl` | `bool` | FB_CM_Base | Get 'Allow Manual Control'  status |
| `p_bStaEnable` | `BOOL` | FB_CM_Base | Get 'Enabled'  status |
| `p_eAlarmState` | `E_Alarm_Severity` | FB_CM_Base | Highest active alarm state |
| `p_itfAlarmCollector` | `ITF_AlarmCollector` | FB_CM_Base | Status of the Alarm Collector |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods

<details>
<summary><strong>m_Off</strong></summary>

Switch the valve off. 
Returns TRUE if Valvue is in OFF position
</details>
<details>
<summary><strong>m_On</strong></summary>

Switch the valve on. 
Returns TRUE IF Valvue is in ON position.
</details>
<details>
<summary><strong>m_Release</strong></summary>

Release the valve, the commands s_bCmdOn and s_bCmdOff will both be set to FALSE. 
 Returns TRUE if valve is in released or unknown position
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
