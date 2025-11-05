
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/3_Equipment_Modules/Base/FB_EM_Base.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/3_Equipment_Modules/Base/FB_EM_Base.TcPOU)

# FB_EM_Base (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_EM_Base {
        +m_AddHmi()
        +m_Main()
        +p_bStaEnable
        +p_bStaSimulation_On
        +p_itfAlarmCollector
        +p_rstStaPackML
        +p_sInstancePath : FB_Base
        +i_bReqEnable : BOOL
        +i_bReqReset : BOOL
        +i_bStaSafetyOk : BOOL
        +i_bReqSimulationOn : BOOL
        +i_itfPackML_Parent : ITF_PackML_Parent
        +i_itfAlarmCollector_Parent : ITF_AlarmCollector
        +q_bStaEnabled : BOOL
        +q_stStaPackML : ST_PackML_Status
        +s_bStaEnable : BOOL
        +s_itfHmi : ITF_Hmi_Base
        +s_bAlwManualControl : BOOL
        +s_fbAlarmCollector : FB_AlarmCollector
        +s_fbAlarmToPackML : FB_AlarmToPackML
        +s_fbPackML : FB_PackML
        +s_bCmdLogging_OverrideDefaultSeverity : BOOL
        +s_eLogging_SeverityLocal : E_LogSeverity
        +s_eLogging_SeverityDefault : E_LogSeverity
        +s_fbSimulation : FB_Simulation
    }

    class FB_BaseExt {
    }

    FB_EM_Base --|> FB_BaseExt : extends

    class ITF_EM_Base {
        <<interface>>
    }

    FB_EM_Base ..|> ITF_EM_Base : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| i_bReqEnable | Input | BOOL | FB_EM_Base | Request to enable the module |
| i_bReqReset | Input | BOOL | FB_EM_Base | Request reset of all alarms etc.. |
| i_bReqSimulationOn | Input | BOOL | FB_EM_Base | Request simulation, no hardware used/needed |
| i_bStaSafetyOk | Input | BOOL | FB_EM_Base | Emergencystops are Ok |
| [i_itfAlarmCollector_Parent](ITF_AlarmCollector-%28ITF%29-GBL) | Input | ITF_AlarmCollector | FB_EM_Base | Interface of the parent alarm collector |
| [i_itfPackML_Parent](ITF_PackML_Parent-%28ITF%29-GBL) | Input | ITF_PackML_Parent | FB_EM_Base | Interface to the parent Omac PackML |
| m_AddHmi | Method |  | FB_EM_Base | Method to add HMI. Returns TRUE if HMI is added. |
| m_Main | Method |  | FB_EM_Base | Main method of the FB |
| q_bStaEnabled | Output | BOOL | FB_EM_Base |  |
| [q_stStaPackML](ST_PackML_Status-%28DUT%29-GBL) | Output | ST_PackML_Status | FB_EM_Base | PackML |
| p_bStaEnable | Property | BOOL | FB_EM_Base | Get 'Enabled'  status |
| p_bStaSimulation_On | Property | BOOL | FB_EM_Base |  |
| [p_itfAlarmCollector](ITF_AlarmCollector-%28ITF%29-GBL) | Property | ITF_AlarmCollector | FB_EM_Base | Property to get Alarm Collector status |
| [p_rstStaPackML](ST_PackML_Status-%28DUT%29-GBL) | Property | REFERENCE TO ST_PackML_Status | FB_EM_Base |  |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GBL) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt](FB_BaseExt-%28POU%29-GBL)
## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqEnable` | `BOOL` | `` | Request to enable the module |
| `i_bReqReset` | `BOOL` | `` | Request reset of all alarms etc.. |
| `i_bStaSafetyOk` | `BOOL` | `` | Emergencystops are Ok |
| `i_bReqSimulationOn` | `BOOL` | `FALSE` | Request simulation, no hardware used/needed |
| `i_itfPackML_Parent` | [ITF_PackML_Parent](ITF_PackML_Parent-%28ITF%29-GBL) | `` | Interface to the parent Omac PackML |
| `i_itfAlarmCollector_Parent` | [ITF_AlarmCollector](ITF_AlarmCollector-%28ITF%29-GBL) | `` | Interface of the parent alarm collector |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaEnabled` | `BOOL` | `` |  |
| `q_stStaPackML` | [ST_PackML_Status](ST_PackML_Status-%28DUT%29-GBL) | `` | PackML |



## Methods

<details>
<summary><strong>m_AddHmi</strong></summary>

Method to add HMI.
Returns TRUE if HMI is added.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfHmi` | `ITF_Hmi_Base` | INPUT |  |
</details>
<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
