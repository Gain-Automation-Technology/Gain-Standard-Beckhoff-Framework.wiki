
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Base/FB_CM_Base.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Base/FB_CM_Base.TcPOU)

# FB_CM_Base (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Locals](#locals)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_CM_Base {
        +m_AddHmi()
        +m_Main()
        +p_bAlwManualCtrl
        +p_bStaEnable
        +p_eAlarmState
        +p_itfAlarmCollector
        +p_sInstancePath : FB_Base
        +i_bReqEnable : BOOL
        +i_bReqReset : BOOL
        +i_bAlwManualCtrl : BOOL
        +i_bReqSimulation : BOOL
        +i_itfAlarmCollector_Parent : ITF_AlarmCollector
        +s_bReqResetAlarms : BOOL
        +s_bReqSimulation : BOOL
        +s_itfHmi : ITF_Hmi_Base
        +s_itfConfig_CmBase : ITF_CM_Base_Config
        +s_fbConfig_CmBase : FB_CM_Base_Config
        +s_itfStatistics_CmBase : ITF_CM_Base_Statistics
        +s_fbStatistics_CmBase : FB_CM_Base_Statistics
        +s_fbAlarmCollector : FB_AlarmCollector
    }

    class FB_BaseExt {
    }

    FB_CM_Base --|> FB_BaseExt : extends

    class ITF_CM_Base {
        <<interface>>
    }

    FB_CM_Base ..|> ITF_CM_Base : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| i_bAlwManualCtrl | Input | BOOL | FB_CM_Base | Allow manual control from HMI block |
| i_bReqEnable | Input | BOOL | FB_CM_Base | Request to enable the module. When not enabled then all actions and alarms are disabled. |
| i_bReqReset | Input | BOOL | FB_CM_Base | Request reset of all alarms. |
| i_bReqSimulation | Input | BOOL | FB_CM_Base | Request simulation, no hardware used/needed |
| [i_itfAlarmCollector_Parent](ITF_AlarmCollector-%28ITF%29-GSBF_Common) | Input | ITF_AlarmCollector | FB_CM_Base | Interface of the parent alarm collector |
| m_AddHmi | Method |  | FB_CM_Base | Method to add HMI. Returns TRUE if HMI is added. |
| m_Main | Method |  | FB_CM_Base | Main method of the FB |
| p_bAlwManualCtrl | Property | bool | FB_CM_Base | Get 'Allow Manual Control'  status |
| p_bStaEnable | Property | BOOL | FB_CM_Base | Get 'Enabled'  status |
| [p_eAlarmState](E_Alarm_Severity-%28DUT%29-GSBF_Common) | Property | E_Alarm_Severity | FB_CM_Base | Highest active alarm state |
| [p_itfAlarmCollector](ITF_AlarmCollector-%28ITF%29-GSBF_Common) | Property | ITF_AlarmCollector | FB_CM_Base | Status of the Alarm Collector |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt](FB_BaseExt-%28POU%29-GSBF_Common)
## Inputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_bReqEnable` | `BOOL` | Request to enable the module. When not enabled then all actions and alarms are disabled. |
| `i_bReqReset` | `BOOL` | Request reset of all alarms. |
| `i_bAlwManualCtrl` | `BOOL` | Allow manual control from HMI block |
| `i_bReqSimulation` | `BOOL` | Request simulation, no hardware used/needed |
| `i_itfAlarmCollector_Parent` | [ITF_AlarmCollector](ITF_AlarmCollector-%28ITF%29-GSBF_Common) | Interface of the parent alarm collector |



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_bReqResetAlarms` | `BOOL` |  |
| `s_bReqSimulation` | `BOOL` |  |
| `s_itfHmi` | [ITF_Hmi_Base](ITF_Hmi_Base-%28ITF%29-GSBF_Common) |  |
| `s_itfConfig_CmBase` | [ITF_CM_Base_Config](ITF_CM_Base_Config-%28ITF%29-GSBF_Common) | Config |
| `s_fbConfig_CmBase` | [FB_CM_Base_Config](FB_CM_Base_Config-%28POU%29-GSBF_Common) |  |
| `s_itfStatistics_CmBase` | [ITF_CM_Base_Statistics](ITF_CM_Base_Statistics-%28ITF%29-GSBF_Common) | Statistics |
| `s_fbStatistics_CmBase` | [FB_CM_Base_Statistics](FB_CM_Base_Statistics-%28POU%29-GSBF_Common) |  |
| `s_fbAlarmCollector` | [FB_AlarmCollector](FB_AlarmCollector-%28POU%29-GSBF_Common) | Alarm control |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bAlwManualCtrl` | `bool` | FB_CM_Base | Get 'Allow Manual Control'  status |
| `p_bStaEnable` | `BOOL` | FB_CM_Base | Get 'Enabled'  status |
| `p_eAlarmState` | `E_Alarm_Severity` | FB_CM_Base | Highest active alarm state |
| `p_itfAlarmCollector` | `ITF_AlarmCollector` | FB_CM_Base | Status of the Alarm Collector |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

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
