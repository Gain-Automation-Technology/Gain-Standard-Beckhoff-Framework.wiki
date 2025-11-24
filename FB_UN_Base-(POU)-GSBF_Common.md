
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/2_Units/Base/FB_UN_Base.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/2_Units/Base/FB_UN_Base.TcPOU)


# FB_UN_Base (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [InOuts](#inouts)
- [Properties](#properties)
- [Methods](#methods)


## Class Diagram
```mermaid
classDiagram
    class FB_UN_Base {
        +m_AddHmi()
        +m_Main()
        +p_bStaEnable
        +p_bStaSimulation_On
        +p_itfAlarmCollector
        +p_rstStaPackML
        +p_sInstancePath : FB_Base
        +i_bReqEnable : BOOL
        +i_bReqReset : BOOL
        +i_bReqSimulationOn : BOOL
        +i_itfAlarmManager : ITF_AlarmCollector
        +i_stPackML_Command : ST_PackML_Command
        +i_itfPackML_StatusManager : ITF_PackML_StatusManager
        +q_bStaEnabled : BOOL
        +q_stStaPackML : ST_PackML_Status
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
| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_bReqEnable` | `BOOL` |  |
| `i_bReqReset` | `BOOL` | Reset command, for example, from the FB_AlarmManager |
| `i_bReqSimulationOn` | `BOOL` | Request simulation, no hardware used/needed |
| `i_itfAlarmManager` | `ITF_AlarmCollector` | Interface of the alarm list manager |
| `i_stPackML_Command` | `ST_PackML_Command` |  |
| `i_itfPackML_StatusManager` | `ITF_PackML_StatusManager` |  |


## Outputs
| Name | Type | Description |
| ---- | ---- | ----------- |
| `q_bStaEnabled` | `BOOL` |  |
| `q_stStaPackML` | `ST_PackML_Status` | PackML |



## Properties
| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bStaEnable` | `BOOL` | FB_UN_Base |  |
| `p_bStaSimulation_On` | `BOOL` | FB_UN_Base |  |
| `p_itfAlarmCollector` | `ITF_AlarmCollector` | FB_UN_Base | Property to get Alarm Collector status |
| `p_rstStaPackML` | `REFERENCE TO ST_PackML_Status` | FB_UN_Base |  |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods
<details>
<summary><strong>m_AddHmi</strong></summary>

Method to add HMI.
Returns TRUE if HMI is added.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfHmi` | `ITF_Hmi_Base` | INPUT | Hmi interface |
</details>
<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
