
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/_DUTs/FB_AlarmHandler_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/_DUTs/FB_AlarmHandler_Config.TcPOU)


# FB_AlarmHandler_Config (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [InOuts](#inouts)
- [Properties](#properties)
- [Methods](#methods)

Configuration for an alarm handler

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
