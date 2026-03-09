
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/3_Equipment_Modules/Base/FB_EM_PackML_Base.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/3_Equipment_Modules/Base/FB_EM_PackML_Base.TcPOU)


# FB_EM_PackML_Base (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Properties](#properties)
- [Methods](#methods)

Base module for a equipment module implementation. This module als has an implementation for the Pack-ML state machine

## Class Diagram
```mermaid
classDiagram
    class FB_EM_PackML_Base {
        +i_bReqEnable : BOOL
        +i_bReqReset : BOOL
        +i_bStaSafetyOk : BOOL
        +i_bReqSimulation : BOOL
        +i_itfPackML_Parent : ITF_PackML_Parent
        +i_itfAlarmCollector_Parent : ITF_AlarmCollector
        +q_stStaPackML : ST_PackML_Status
        +p_bReqEnable : BOOL
        +p_bReqReset : BOOL
        +p_bReqSimulation : BOOL
        +p_bStaSafetyOk : BOOL
        +p_itfAlarmCollector : ITF_AlarmCollector
        +p_itfAlarmCollector_Parent : ITF_AlarmCollector
        +p_itfPackML_Parent : ITF_PackML_Parent
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_Main()
    }

    class FB_BaseExt {
    }

    FB_EM_PackML_Base --|> FB_BaseExt : extends

    class ITF_EM_PackML_Base {
        <<interface>>
    }

    FB_EM_PackML_Base ..|> ITF_EM_PackML_Base : implements
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_bReqEnable` | `BOOL` |  | Request to enable the module |
| `i_bReqReset` | `BOOL` |  | Request reset of all alarms etc.. |
| `i_bStaSafetyOk` | `BOOL` |  | Emergencystops are Ok |
| `i_bReqSimulation` | `BOOL` |  | Request simulation, no hardware used/needed |
| `i_itfPackML_Parent` | `ITF_PackML_Parent` |  | Interface to the parent Omac PackML |
| `i_itfAlarmCollector_Parent` | `ITF_AlarmCollector` |  | Interface of the parent alarm collector |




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
| `p_bStaSafetyOk` | `BOOL` |  | Emergencystops are Ok |
| `p_itfAlarmCollector` | `ITF_AlarmCollector` |  | Property to get Alarm Collector status |
| `p_itfAlarmCollector_Parent` | `ITF_AlarmCollector` |  | Status of the Alarm Collector |
| `p_itfPackML_Parent` | `ITF_PackML_Parent` |  | Interface to the parent Omac PackML |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
