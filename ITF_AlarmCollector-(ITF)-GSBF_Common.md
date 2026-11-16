
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_AlarmCollector (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmCollector/_DUTs/ITF_AlarmCollector.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmCollector/_DUTs/ITF_AlarmCollector.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class ITF_AlarmCollector {
        <<interface>>
        +p_bStaDisabled : bool
        +p_bStaRaised : BOOL
        +p_eAlarmState : E_Alarm_Severity
        +p_eHandlersAlarmState : E_Alarm_Severity
        +p_itfParentCollector : ITF_AlarmCollector
        +p_nStaNrOfAlarmHandlers : UINT
        +p_raitfAlarmHandlers : REFERENCE TO ARRAY[1..Param_Alarms.c_nMaxHandlersPerCollector] OF ITF_AlarmHandler
        +p_stCfgEventEntry : TcEventEntry
        +m_AddAlarmCollector() BOOL
        +m_AddAlarmHandler() BOOL
        +m_CmdClear()
        +m_GetActiveAlarms() UINT
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_AlarmCollector:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_bStaDisabled` | `bool` | If true, the alarmcollector is disabled. |
| `p_bStaRaised` | `BOOL` | An alarm is raised |
| `p_eAlarmState` | [E_Alarm_Severity](E_Alarm_Severity-%28DUT%29-GSBF_Common) | Highest active alarm state |
| `p_eHandlersAlarmState` | [E_Alarm_Severity](E_Alarm_Severity-%28DUT%29-GSBF_Common) | Highest active alarm state for the handlers attached to the collector |
| `p_itfParentCollector` | [ITF_AlarmCollector](ITF_AlarmCollector-%28ITF%29-GSBF_Common) | Get the parent of this collector |
| `p_nStaNrOfAlarmHandlers` | `UINT` | Actual number of assigned alarm handlers to the list of alarm handlers |
| `p_raitfAlarmHandlers` | [REFERENCE TO ARRAY[1..Param_Alarms.c_nMaxHandlersPerCollector] OF ITF_AlarmHandler](ITF_AlarmHandler-%28ITF%29-GSBF_Common) | Reference to list of interfaces of alarm handlers |
| `p_stCfgEventEntry` | `TcEventEntry` | Optional. Event entry |
## Methods

<details>
<summary><strong>m_AddAlarmCollector</strong> → BOOL</summary>

Method to assign a child alarm collector to the list of child alarm collectors at the alarm collector

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfAlarmCollector` | [ITF_AlarmCollector](ITF_AlarmCollector-%28ITF%29-GSBF_Common) | INPUT | Interface with alarm collector |

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_AddAlarmHandler</strong> → BOOL</summary>

Method to assign an alarm handler to the list of alarm handlers at the alarm collector

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfAlarmHandler` | [ITF_AlarmHandler](ITF_AlarmHandler-%28ITF%29-GSBF_Common) | INPUT | Hmi interface |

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
| `i_eMinSeverity` | [E_Alarm_Severity](E_Alarm_Severity-%28DUT%29-GSBF_Common) | INPUT | Minimum serverity level of alarm to add to list |
| `i_eMaxSeverity` | [E_Alarm_Severity](E_Alarm_Severity-%28DUT%29-GSBF_Common) | INPUT | Minimum serverity level of alarm to add to list |
| `q_aitfAlarms` | [ARRAY[1..Param_Alarms.c_nMaxNrOfListEntries] OF ITF_AlarmHandler](ITF_AlarmHandler-%28ITF%29-GSBF_Common) | OUTPUT | Result |

#### Returns
**UINT**
</details>

