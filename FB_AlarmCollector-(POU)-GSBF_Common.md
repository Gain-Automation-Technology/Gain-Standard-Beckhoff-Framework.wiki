
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmCollector/FB_AlarmCollector.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmCollector/FB_AlarmCollector.TcPOU)


# FB_AlarmCollector (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Properties](#properties)
- [Methods](#methods)

Collects all alarm handlers into a list, Collects all alarm action states of connected alarm handlers and child alarm collectors

## Class Diagram
```mermaid
classDiagram
    class FB_AlarmCollector {
        +i_bReqEnable : BOOL
        +i_bReqReset : BOOL
        +i_itfAlarmCollector_Parent : ITF_AlarmCollector
        +q_bReqReset : BOOL
        +q_bOsrReset : BOOL
        +q_bOsfReset : BOOL
        +p_bStaDisabled : BOOL
        +p_bStaRaised : BOOL
        +p_eAlarmState : E_Alarm_Severity
        +p_eHandlersAlarmState : E_Alarm_Severity
        +p_itfParentCollector : ITF_AlarmCollector
        +p_nStaNrOfAlarmHandlers : UINT
        +p_raitfAlarmHandlers : REFERENCE TO ARRAY[1..Param_Alarms.c_nMaxHandlersPerCollector] OF ITF_AlarmHandler
        +p_stCfgEventEntry : TcEventEntry
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_AddAlarmCollector() : BOOL
        +m_AddAlarmHandler() : BOOL
        +m_CmdClear()
        +m_GetActiveAlarms() : UINT
        +m_Main()
    }

    class FB_BaseExt {
    }

    FB_AlarmCollector --|> FB_BaseExt : extends

    class ITF_AlarmCollector {
        <<interface>>
    }

    FB_AlarmCollector ..|> ITF_AlarmCollector : implements
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_bReqEnable` | `BOOL` |  | Enable (1 = enabled) |
| `i_bReqReset` | `BOOL` |  | Reset message (1 = reset) |
| `i_itfAlarmCollector_Parent` | `ITF_AlarmCollector` |  | Interface to parent alarm collector |




## Outputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `q_bReqReset` | `BOOL` |  | Request reset |
| `q_bOsrReset` | `BOOL` |  | Rising edge reset |
| `q_bOsfReset` | `BOOL` |  | Falling edge reset |







## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bStaDisabled` | `BOOL` |  | If true, the alarmcollector is disabled. |
| `p_bStaRaised` | `BOOL` |  | An alarm is raised |
| `p_eAlarmState` | `E_Alarm_Severity` |  | Highest active alarm state |
| `p_eHandlersAlarmState` | `E_Alarm_Severity` |  | Highest active alarm state for the handlers attached to the collector |
| `p_itfParentCollector` | `ITF_AlarmCollector` |  | Get the parent of this collector |
| `p_nStaNrOfAlarmHandlers` | `UINT` |  | Actual number of assigned alarm handlers to the list of alarm handlers |
| `p_raitfAlarmHandlers` | `REFERENCE TO ARRAY[1..Param_Alarms.c_nMaxHandlersPerCollector] OF ITF_AlarmHandler` |  | Reference to list of interfaces of alarm handlers |
| `p_stCfgEventEntry` | `TcEventEntry` |  | Optional. Event entry |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
<details>
<summary><strong>m_AddAlarmCollector</strong> → BOOL</summary>

Method to assign a child alarm collector to the list of child alarm collectors at the alarm collector
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfAlarmCollector` | `ITF_AlarmCollector` | INPUT | Interface with alarm collector |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_AddAlarmHandler</strong> → BOOL</summary>

Method to assign an alarm handler to the list of alarm handlers at the alarm collector
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfAlarmHandler` | `ITF_AlarmHandler` | INPUT | Hmi interface |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_CmdClear</strong></summary>

Methode to clear all the raised alarms
</details>
<details>
<summary><strong>m_GetActiveAlarms</strong> → UINT</summary>

Get all alarms with a higher or same severity level as i_eMinSeverity
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_eMinSeverity` | `E_Alarm_Severity` | INPUT | Minimum serverity level of alarm to add to list |
| `i_eMaxSeverity` | `E_Alarm_Severity` | INPUT | Minimum serverity level of alarm to add to list |
| `q_aitfAlarms` | `ARRAY[1..Param_Alarms.c_nMaxNrOfListEntries] OF ITF_AlarmHandler` | OUTPUT | Result |
#### Returns
**UINT**
</details>
<details>
<summary><strong>m_Main</strong></summary>

Main method of the Alarm collector
</details>
