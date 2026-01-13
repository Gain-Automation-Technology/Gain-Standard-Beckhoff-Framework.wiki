
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/2_Units/Base/FB_UN_Base.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/2_Units/Base/FB_UN_Base.TcPOU)


# FB_UN_Base (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Properties](#properties)
- [Methods](#methods)

Base module for a unit implementation. This module als has an implementation for the Pack-ML state machine

## Class Diagram
```mermaid
classDiagram
    class FB_UN_Base {
        +i_bReqEnable : BOOL
        +i_bReqReset : BOOL
        +i_bReqSimulation : BOOL
        +i_itfAlarmManager : ITF_AlarmCollector
        +p_bStaEnable : BOOL
        +p_bStaSimulation : BOOL
        +p_itfAlarmCollector : ITF_AlarmCollector
        +p_rstCommand : Reference to ST_PackML_Command
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_Main()
    }

    class FB_BaseExt {
    }

    FB_UN_Base --|> FB_BaseExt : extends

    class ITF_UN_Base {
        <<interface>>
    }

    FB_UN_Base ..|> ITF_UN_Base : implements
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_bReqEnable` | `BOOL` |  | Request to enable the module |
| `i_bReqReset` | `BOOL` |  | Reset command, for example, from the FB_AlarmManager |
| `i_bReqSimulation` | `BOOL` |  | Request simulation, no hardware used/needed |
| `i_itfAlarmManager` | `ITF_AlarmCollector` |  | Interface of the alarm list manager |











## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bStaEnable` | `BOOL` |  | Get 'Enabled' status. |
| `p_bStaSimulation` | `BOOL` |  | Simulation active status. |
| `p_itfAlarmCollector` | `ITF_AlarmCollector` |  | Property to get Alarm Collector status |
| `p_rstCommand` | `Reference to ST_PackML_Command` |  | PackML command structure reference. |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
