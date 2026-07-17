
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/2_Units/Base/FB_UN_PackML_Base.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/2_Units/Base/FB_UN_PackML_Base.TcPOU)


# FB_UN_PackML_Base (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Properties](#properties)
- [Methods](#methods)

Base module for a unit implementation. This module als has an implementation for the Pack-ML state machine

## Class Diagram
```mermaid
classDiagram
    class FB_UN_PackML_Base {
        +i_itfPackML_Parent : ITF_PackML_StatusManager
        +i_bReqEnable : BOOL [FB_UN_Base]
        +i_bReqReset : BOOL [FB_UN_Base]
        +i_bReqSimulation : BOOL [FB_UN_Base]
        +i_itfAlarmCollector_Parent : ITF_AlarmCollector [FB_UN_Base]
        +q_stStaPackML : ST_PackML_Status
        +p_itfPackML_Parent : ITF_PackML_StatusManager
        +p_rstCommand : Reference to ST_PackML_Command
        +p_rstStaPackML : REFERENCE TO ST_PackML_Status
        +p_bReqEnable : BOOL [FB_UN_Base]
        +p_bReqReset : BOOL [FB_UN_Base]
        +p_bReqSimulation : BOOL [FB_UN_Base]
        +p_itfAlarmCollector : ITF_AlarmCollector [FB_UN_Base]
        +p_itfAlarmCollector_Parent : ITF_AlarmCollector [FB_UN_Base]
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_Main() [FB_UN_Base]
    }

    class FB_UN_Base {
    }

    FB_UN_PackML_Base --|> FB_UN_Base : extends

    class ITF_UN_PackML_Base {
        <<interface>>
    }

    FB_UN_PackML_Base ..|> ITF_UN_PackML_Base : implements
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_itfPackML_Parent` | `ITF_PackML_StatusManager` |  | PackML parent status manager interface |
| `i_bReqEnable` | `BOOL` | FB_UN_Base | Request to enable the module |
| `i_bReqReset` | `BOOL` | FB_UN_Base | Reset command, for example, from the FB_AlarmManager |
| `i_bReqSimulation` | `BOOL` | FB_UN_Base | Request simulation, no hardware used/needed |
| `i_itfAlarmCollector_Parent` | `ITF_AlarmCollector` | FB_UN_Base | Interface of the parent alarm collector |




## Outputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `q_stStaPackML` | `ST_PackML_Status` |  | PackML status |







## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_itfPackML_Parent` | `ITF_PackML_StatusManager` |  | Interface to the packML parent status manager |
| `p_rstCommand` | `Reference to ST_PackML_Command` |  | PackML command structure reference. |
| `p_rstStaPackML` | `REFERENCE TO ST_PackML_Status` |  | PackML status structure reference. |
| `p_bReqEnable` | `BOOL` | FB_UN_Base | Get 'Enabled' status. |
| `p_bReqReset` | `BOOL` | FB_UN_Base | Request reset of all alarms. |
| `p_bReqSimulation` | `BOOL` | FB_UN_Base | Simulation active status. |
| `p_itfAlarmCollector` | `ITF_AlarmCollector` | FB_UN_Base | Property to get Alarm Collector status |
| `p_itfAlarmCollector_Parent` | `ITF_AlarmCollector` | FB_UN_Base | Status of the Alarm Collector |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_UN_Base-%28POU%29-GSBF_Common">FB_UN_Base</a>)</em></strong></summary>

Main method of the FB
</details>
