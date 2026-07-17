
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
        +i_itfPackML_Parent : ITF_PackML_Parent
        +i_bReqEnable : BOOL [FB_EM_Base]
        +i_bReqReset : BOOL [FB_EM_Base]
        +i_bStaSafetyOk : BOOL [FB_EM_Base]
        +i_bReqSimulation : BOOL [FB_EM_Base]
        +i_itfAlarmCollector_Parent : ITF_AlarmCollector [FB_EM_Base]
        +q_stStaPackML : ST_PackML_Status
        +p_itfPackML_Parent : ITF_PackML_Parent
        +p_bReqEnable : BOOL [FB_EM_Base]
        +p_bReqReset : BOOL [FB_EM_Base]
        +p_bReqSimulation : BOOL [FB_EM_Base]
        +p_bStaSafetyOk : BOOL [FB_EM_Base]
        +p_itfAlarmCollector : ITF_AlarmCollector [FB_EM_Base]
        +p_itfAlarmCollector_Parent : ITF_AlarmCollector [FB_EM_Base]
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_Main() [FB_EM_Base]
    }

    class FB_EM_Base {
    }

    FB_EM_PackML_Base --|> FB_EM_Base : extends

    class ITF_EM_PackML_Base {
        <<interface>>
    }

    FB_EM_PackML_Base ..|> ITF_EM_PackML_Base : implements
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_itfPackML_Parent` | `ITF_PackML_Parent` |  | Interface to the parent Omac PackML |
| `i_bReqEnable` | `BOOL` | FB_EM_Base | Request to enable the module |
| `i_bReqReset` | `BOOL` | FB_EM_Base | Request reset of all alarms etc.. |
| `i_bStaSafetyOk` | `BOOL` | FB_EM_Base | Emergencystops are Ok |
| `i_bReqSimulation` | `BOOL` | FB_EM_Base | Request simulation, no hardware used/needed |
| `i_itfAlarmCollector_Parent` | `ITF_AlarmCollector` | FB_EM_Base | Interface of the parent alarm collector |




## Outputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `q_stStaPackML` | `ST_PackML_Status` |  | PackML status |







## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_itfPackML_Parent` | `ITF_PackML_Parent` |  | Interface to the parent Omac PackML |
| `p_bReqEnable` | `BOOL` | FB_EM_Base | Get 'Enabled' status. |
| `p_bReqReset` | `BOOL` | FB_EM_Base | Request reset of all alarms. |
| `p_bReqSimulation` | `BOOL` | FB_EM_Base | Simulation active status. |
| `p_bStaSafetyOk` | `BOOL` | FB_EM_Base | Emergencystops are Ok |
| `p_itfAlarmCollector` | `ITF_AlarmCollector` | FB_EM_Base | Property to get Alarm Collector status |
| `p_itfAlarmCollector_Parent` | `ITF_AlarmCollector` | FB_EM_Base | Status of the Alarm Collector |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_EM_Base-%28POU%29-GSBF_Common">FB_EM_Base</a>)</em></strong></summary>

Main method of the FB
</details>
