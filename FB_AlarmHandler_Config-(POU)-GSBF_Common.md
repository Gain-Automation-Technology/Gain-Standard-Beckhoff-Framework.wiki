
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/_DUTs/FB_AlarmHandler_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/_DUTs/FB_AlarmHandler_Config.TcPOU)

# FB_AlarmHandler_Config (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Locals](#locals)
## Class Diagram

```mermaid
classDiagram
    class FB_AlarmHandler_Config {
        +m_Main() : FB_Base
        +p_bCfgAutoReset
        +p_bCfgEnable
        +p_eCfgSeverity
        +p_nCfgId
        +p_stCfgEventEntry
        +p_tmCfgDelay
        +p_sInstancePath : FB_Base
        +s_bCfgEnable : BOOL
        +s_tmCfgDelay : TIME
        +s_eCfgSeverity : E_Alarm_Severity
        +s_bCfgAutoReset : BOOL
        +s_stCfgEventEntry : TcEventEntry
        +s_nCfgId : LINT
    }

    class FB_Base {
    }

    FB_AlarmHandler_Config --|> FB_Base : extends

    class ITF_AlarmHandler_Config {
        <<interface>>
    }

    FB_AlarmHandler_Config ..|> ITF_AlarmHandler_Config : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_Main | Method |  | [FB_Base](FB_Base-%28POU%29-GSBF_Common) | Main method of the FB |
| p_bCfgAutoReset | Property | BOOL | FB_AlarmHandler_Config | If true, the alarm will reset itself when CmdRaise is inactive. |
| p_bCfgEnable | Property | BOOL | FB_AlarmHandler_Config | If true, the alarm is enabled. |
| [p_eCfgSeverity](E_Alarm_Severity-%28DUT%29-GSBF_Common) | Property | E_Alarm_Severity | FB_AlarmHandler_Config |  |
| p_nCfgId | Property | LINT | FB_AlarmHandler_Config | Optional event Id |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |
| p_stCfgEventEntry | Property | TcEventEntry | FB_AlarmHandler_Config | Optional. Event entry |
| p_tmCfgDelay | Property | TIME | FB_AlarmHandler_Config | Alarm delay time |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GSBF_Common)



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_bCfgEnable` | `BOOL` | Enable of the alarm |
| `s_tmCfgDelay` | `TIME` | Alarm delay time (T#s) |
| `s_eCfgSeverity` | [E_Alarm_Severity](E_Alarm_Severity-%28DUT%29-GSBF_Common) | Alarm serverity. |
| `s_bCfgAutoReset` | `BOOL` | Alarm will reset itself when CmdRaise is inactive |
| `s_stCfgEventEntry` | `TcEventEntry` | Optional. Event entry |
| `s_nCfgId` | `LINT` | Optional ID for other Hmi's than Twincat |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bCfgAutoReset` | `BOOL` | FB_AlarmHandler_Config | If true, the alarm will reset itself when CmdRaise is inactive. |
| `p_bCfgEnable` | `BOOL` | FB_AlarmHandler_Config | If true, the alarm is enabled. |
| `p_eCfgSeverity` | `E_Alarm_Severity` | FB_AlarmHandler_Config |  |
| `p_nCfgId` | `LINT` | FB_AlarmHandler_Config | Optional event Id |
| `p_stCfgEventEntry` | `TcEventEntry` | FB_AlarmHandler_Config | Optional. Event entry |
| `p_tmCfgDelay` | `TIME` | FB_AlarmHandler_Config | Alarm delay time |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods

<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
