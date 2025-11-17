
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmCollector/FB_AlarmCollector.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmCollector/FB_AlarmCollector.TcPOU)

# FB_AlarmCollector (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)- [Locals](#locals)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_AlarmCollector {
        +m_AddAlarmCollector()
        +m_AddAlarmHandler()
        +m_CmdClear()
        +m_GetActiveAlarms()
        +m_GetCfgEventEntries()
        +m_Main()
        +p_bStaDisabled
        +p_bStaRaised
        +p_eAlarmState
        +p_nStaNrOfAlarmHandlers
        +p_raitfAlarmHandlers
        +p_stCfgEventEntry
        +p_sInstancePath : FB_Base
        +i_bReqEnable : BOOL
        +i_bReqReset : BOOL
        +i_itfAlarmCollector_Parent : ITF_AlarmCollector
        +q_bReqReset : BOOL
        +q_bOsrReset : BOOL
        +q_bOsfReset : BOOL
        +s_bStaRaised : BOOL
        +s_eAlarmState : E_Alarm_Severity
        +s_OsrCmdReset : R_TRIG
        +s_OsfCmdReset : F_TRIG
        +s_tpReset : TP
        +s_aitfAlarmHandlerList : ARRAY[1..Param_Alarms.c_nMaxHandlersPerCollector] OF ITF_AlarmHandler
        +s_nAlarmHandlerList_Nr : UINT
        +s_aitfAlarmCollectorList : ARRAY[1..Param_Alarms.c_nMaxChildCollectorsPerCollector] OF ITF_AlarmCollector
        +s_nAlarmCollectorList_Nr : UINT
        +s_stCfgEventEntry : TcEventEntry
    }

    class FB_BaseExt {
    }

    FB_AlarmCollector --|> FB_BaseExt : extends

    class ITF_AlarmCollector {
        <<interface>>
    }

    FB_AlarmCollector ..|> ITF_AlarmCollector : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| i_bReqEnable | Input | BOOL | FB_AlarmCollector | Enable (1 = enabled) |
| i_bReqReset | Input | BOOL | FB_AlarmCollector | Reset message (1 = reset) |
| [i_itfAlarmCollector_Parent](ITF_AlarmCollector-%28ITF%29-GSBF_Common) | Input | ITF_AlarmCollector | FB_AlarmCollector | Interface to parent alarm collector |
| m_AddAlarmCollector | Method | BOOL | FB_AlarmCollector | Method to assign a child alarm collector to the list of child alarm collectors at the alarm collector |
| m_AddAlarmHandler | Method | BOOL | FB_AlarmCollector | Method to assign an alarm handler to the list of alarm handlers at the alarm collector |
| m_CmdClear | Method |  | FB_AlarmCollector | Methode to clear all the raised alarms |
| m_GetActiveAlarms | Method | UINT | FB_AlarmCollector | Get all alarms with a higher or same severity level as i_eMinSeverity |
| m_GetCfgEventEntries | Method | ARRAY[1..10] OF TcEventEntry | FB_AlarmCollector | Get cfg event entries |
| m_Main | Method |  | FB_AlarmCollector | Main method of the Alarm collector |
| q_bOsfReset | Output | BOOL | FB_AlarmCollector |  |
| q_bOsrReset | Output | BOOL | FB_AlarmCollector |  |
| q_bReqReset | Output | BOOL | FB_AlarmCollector |  |
| p_bStaDisabled | Property | BOOL | FB_AlarmCollector | If true, the alarmcollector is disabled. |
| p_bStaRaised | Property | BOOL | FB_AlarmCollector | An alarm is raised |
| [p_eAlarmState](E_Alarm_Severity-%28DUT%29-GSBF_Common) | Property | E_Alarm_Severity | FB_AlarmCollector | Highest active alarm state |
| p_nStaNrOfAlarmHandlers | Property | UINT | FB_AlarmCollector | Actual number of assigned alarm handlers to the list of alarm handlers |
| [p_raitfAlarmHandlers](ITF_AlarmHandler-%28ITF%29-GSBF_Common) | Property | REFERENCE TO ARRAY[1..Param_Alarms.c_nMaxHandlersPerCollector] OF ITF_AlarmHandler | FB_AlarmCollector | Reference to list of interfaces of alarm handlers |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |
| p_stCfgEventEntry | Property | TcEventEntry | FB_AlarmCollector | Optional. Event entry |

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt](FB_BaseExt-%28POU%29-GSBF_Common)
## Inputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_bReqEnable` | `BOOL` | Enable (1 = enabled) |
| `i_bReqReset` | `BOOL` | Reset message (1 = reset) |
| `i_itfAlarmCollector_Parent` | [ITF_AlarmCollector](ITF_AlarmCollector-%28ITF%29-GSBF_Common) | Interface to parent alarm collector |

## Outputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `q_bReqReset` | `BOOL` |  |
| `q_bOsrReset` | `BOOL` |  |
| `q_bOsfReset` | `BOOL` |  |


## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_bStaRaised` | `BOOL` |  |
| `s_eAlarmState` | [E_Alarm_Severity](E_Alarm_Severity-%28DUT%29-GSBF_Common) |  |
| `s_OsrCmdReset` | `R_TRIG` |  |
| `s_OsfCmdReset` | `F_TRIG` |  |
| `s_tpReset` | `TP` |  |
| `s_aitfAlarmHandlerList` | [ARRAY[1..Param_Alarms.c_nMaxHandlersPerCollector] OF ITF_AlarmHandler](ITF_AlarmHandler-%28ITF%29-GSBF_Common) | List of AlarmHandlers |
| `s_nAlarmHandlerList_Nr` | `UINT` |  |
| `s_aitfAlarmCollectorList` | [ARRAY[1..Param_Alarms.c_nMaxChildCollectorsPerCollector] OF ITF_AlarmCollector](ITF_AlarmCollector-%28ITF%29-GSBF_Common) | List of AlarmCollectors |
| `s_nAlarmCollectorList_Nr` | `UINT` |  |
| `s_stCfgEventEntry` | `TcEventEntry` |  |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bStaDisabled` | `BOOL` | FB_AlarmCollector | If true, the alarmcollector is disabled. |
| `p_bStaRaised` | `BOOL` | FB_AlarmCollector | An alarm is raised |
| `p_eAlarmState` | `E_Alarm_Severity` | FB_AlarmCollector | Highest active alarm state |
| `p_nStaNrOfAlarmHandlers` | `UINT` | FB_AlarmCollector | Actual number of assigned alarm handlers to the list of alarm handlers |
| `p_raitfAlarmHandlers` | `REFERENCE TO ARRAY[1..Param_Alarms.c_nMaxHandlersPerCollector] OF ITF_AlarmHandler` | FB_AlarmCollector | Reference to list of interfaces of alarm handlers |
| `p_stCfgEventEntry` | `TcEventEntry` | FB_AlarmCollector | Optional. Event entry |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods

<details>
<summary><strong>m_AddAlarmCollector</strong> → BOOL</summary>

Method to assign a child alarm collector to the list of child alarm collectors at the alarm collector
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfAlarmCollector` | `ITF_AlarmCollector` | INPUT |  |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_AddAlarmHandler</strong> → BOOL</summary>

Method to assign an alarm handler to the list of alarm handlers at the alarm collector
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfAlarmHandler` | `ITF_AlarmHandler` | INPUT |  |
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
| `i_eMinSeverity` | `E_Alarm_Severity` | INPUT |  |
| `i_eMaxSeverity` | `E_Alarm_Severity` | INPUT |  |
| `q_aitfAlarms` | `ARRAY[1..Param_Alarms.c_nMaxNrOfListEntries] OF ITF_AlarmHandler` | OUTPUT |  |
#### Returns
**UINT**
</details>
<details>
<summary><strong>m_GetCfgEventEntries</strong> → ARRAY[1..10] OF TcEventEntry</summary>

Get cfg event entries
#### Returns
**ARRAY[1..10] OF TcEventEntry**
</details>
<details>
<summary><strong>m_Main</strong></summary>

Main method of the Alarm collector
</details>
