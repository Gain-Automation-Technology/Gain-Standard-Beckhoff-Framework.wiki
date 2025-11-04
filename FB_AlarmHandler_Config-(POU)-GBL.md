
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/_DUTs/FB_AlarmHandler_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/_DUTs/FB_AlarmHandler_Config.TcPOU)

# FB_AlarmHandler_Config (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)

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
| m_Main | Method |  | [FB_Base](FB_Base-%28POU%29-GBL) | Main method of the FB |
| p_bCfgAutoReset | Property | BOOL | FB_AlarmHandler_Config | If true, the alarm will reset itself when CmdRaise is inactive. |
| p_bCfgEnable | Property | BOOL | FB_AlarmHandler_Config | If true, the alarm is enabled. |
| [p_eCfgSeverity](E_Alarm_Severity-%28DUT%29-GBL) | Property | E_Alarm_Severity | FB_AlarmHandler_Config |  |
| p_nCfgId | Property | LINT | FB_AlarmHandler_Config | Optional event Id |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GBL) |  |
| p_stCfgEventEntry | Property | TcEventEntry | FB_AlarmHandler_Config | Optional. Event entry |
| p_tmCfgDelay | Property | TIME | FB_AlarmHandler_Config | Alarm delay time |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)




## Methods

<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GBL">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
