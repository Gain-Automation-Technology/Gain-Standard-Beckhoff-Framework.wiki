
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
        +i_bReqEnable : BOOL
        +i_bReqReset : BOOL
        +i_bReqSimulation : BOOL
        +i_itfAlarmCollector_Parent : ITF_AlarmCollector
        +i_itfPackML_Parent : ITF_PackML_StatusManager
        +q_stStaPackML : ST_PackML_Status
        +p_bReqEnable : BOOL
        +p_bReqReset : BOOL
        +p_bReqSimulation : BOOL
        +p_itfAlarmCollector : ITF_AlarmCollector
        +p_itfAlarmCollector_Parent : ITF_AlarmCollector
        +p_itfPackML_Parent : ITF_PackML_StatusManager
        +p_rstCommand : Reference to ST_PackML_Command
        +p_rstStaPackML : REFERENCE TO ST_PackML_Status
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_Main()
    }

    class FB_BaseExt {
    }

    FB_UN_PackML_Base --|> FB_BaseExt : extends

    class ITF_UN_PackML_Base {
        <<interface>>
    }

    FB_UN_PackML_Base ..|> ITF_UN_PackML_Base : implements

    class ITF_Module_PackML {
        <<interface>>
    }

    FB_UN_PackML_Base ..|> ITF_Module_PackML : implements
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_bReqEnable` | `BOOL` |  | Request to enable the module |
| `i_bReqReset` | `BOOL` |  | Reset command, for example, from the FB_AlarmManager |
| `i_bReqSimulation` | `BOOL` |  | Request simulation, no hardware used/needed |
| `i_itfAlarmCollector_Parent` | `ITF_AlarmCollector` |  | Interface of the parent alarm collector |
| `i_itfPackML_Parent` | `ITF_PackML_StatusManager` |  | PackML parent status manager interface |




## Outputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `q_stStaPackML` | `ST_PackML_Status` |  | PackML status |







## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bReqEnable` | `BOOL` |  | Get 'Enabled' status. |
| `p_bReqReset` | `BOOL` |  | Request reset of all alarms. |
| `p_bReqSimulation` | `BOOL` |  | Simulation active status. |
| `p_itfAlarmCollector` | `ITF_AlarmCollector` |  | Property to get Alarm Collector status |
| `p_itfAlarmCollector_Parent` | `ITF_AlarmCollector` |  | Status of the Alarm Collector |
| `p_itfPackML_Parent` | `ITF_PackML_StatusManager` |  | Interface to the packML parent status manager |
| `p_rstCommand` | `Reference to ST_PackML_Command` |  | PackML command structure reference. |
| `p_rstStaPackML` | `REFERENCE TO ST_PackML_Status` |  | PackML status structure reference. |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
