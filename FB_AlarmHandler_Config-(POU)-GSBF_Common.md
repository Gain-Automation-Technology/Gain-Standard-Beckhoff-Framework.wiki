
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/_DUTs/FB_AlarmHandler_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/_DUTs/FB_AlarmHandler_Config.TcPOU)


# FB_AlarmHandler_Config (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)

Configuration for an alarm handler

## Class Diagram
```mermaid
classDiagram
    class FB_AlarmHandler_Config {
        +p_bCfgAutoReset : BOOL
        +p_bCfgEnable : BOOL
        +p_eCfgSeverity : E_Alarm_Severity
        +p_nCfgId : LINT
        +p_stCfgEventEntry : TcEventEntry
        +p_tmCfgDelay : TIME
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_Main() [FB_Base]
    }

    class FB_Base {
    }

    FB_AlarmHandler_Config --|> FB_Base : extends

    class ITF_AlarmHandler_Config {
        <<interface>>
    }

    FB_AlarmHandler_Config ..|> ITF_AlarmHandler_Config : implements
```












## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bCfgAutoReset` | `BOOL` |  | If true, the alarm will reset itself when CmdRaise is inactive. |
| `p_bCfgEnable` | `BOOL` |  | If true, the alarm is enabled. |
| `p_eCfgSeverity` | `E_Alarm_Severity` |  | Configured alarm severity. |
| `p_nCfgId` | `LINT` |  | Optional event Id |
| `p_stCfgEventEntry` | `TcEventEntry` |  | Optional. Event entry |
| `p_tmCfgDelay` | `TIME` |  | Alarm delay time |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
