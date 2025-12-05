
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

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
        +m_AddHmi()
        +m_Main()
        +p_bStaEnable
        +p_bStaSimulation
        +p_itfAlarmCollector
        +p_rstStaPackML
        +p_sInstancePath : FB_Base
        +i_bReqEnable : BOOL
        +i_bReqReset : BOOL
        +i_bStaSafetyOk : BOOL
        +i_bReqSimulation : BOOL
        +i_itfPackML_Parent : ITF_PackML_Parent
        +i_itfAlarmCollector_Parent : ITF_AlarmCollector
        +q_stStaPackML : ST_PackML_Status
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
| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_bReqEnable` | `BOOL` | Request to enable the module |
| `i_bReqReset` | `BOOL` | Request reset of all alarms etc.. |
| `i_bStaSafetyOk` | `BOOL` | Emergencystops are Ok |
| `i_bReqSimulation` | `BOOL` | Request simulation, no hardware used/needed |
| `i_itfPackML_Parent` | `` | Interface to the parent Omac PackML |
| `i_itfAlarmCollector_Parent` | `` | Interface of the parent alarm collector |




## Outputs
| Name | Type | Description |
| ---- | ---- | ----------- |
| `q_stStaPackML` | `` | PackML |





## Properties
| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bStaEnable` | `BOOL` | FB_EM_PackML_Base | Get 'Enabled'  status |
| `p_bStaSimulation` | `BOOL` | FB_EM_PackML_Base |  |
| `p_itfAlarmCollector` | `` | FB_EM_PackML_Base | Property to get Alarm Collector status |
| `p_rstStaPackML` | `` | FB_EM_PackML_Base |  |
| `p_sInstancePath` | `` | FB_Base |  |

## Methods
<details>
<summary><strong>m_AddHmi</strong></summary>

Method to add HMI.
Returns TRUE if HMI is added.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfHmi` | `` | INPUT | Hmi interface |
</details>
<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
