
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_AlarmCollector (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmCollector/_DUTs/ITF_AlarmCollector.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmCollector/_DUTs/ITF_AlarmCollector.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_AlarmCollector {
        <<interface>>
        +p_bStaDisabled : bool
        +p_bStaRaised : BOOL
        +p_eAlarmState : E_Alarm_Severity
        +p_nStaNrOfAlarmHandlers : UINT
        +p_raitfAlarmHandlers : REFERENCE TO ARRAY[1..Param_Alarms.c_nMaxHandlersPerCollector] OF ITF_AlarmHandler
        +m_AddAlarmCollector() BOOL
        +m_AddAlarmHandler() BOOL
        +m_CmdClear()
        +m_GetActiveAlarms() UINT
        +m_GetCfgEventEntries() ARRAY[1..10] OF TcEventEntry
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_AlarmCollector:::interfaceClass
```

## Methods

<details>
<summary><strong>m_AddAlarmCollector</strong> → BOOL</summary>

Method to assign a child alarm collector to the list of child alarm collectors at the alarm collector

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfAlarmCollector` | [ITF_AlarmCollector](ITF_AlarmCollector-%28ITF%29-GSBF_Common) | INPUT |  |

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

<details>
<summary><strong>m_GetCfgEventEntries</strong> → ARRAY[1..10] OF TcEventEntry</summary>

Auto-generated description for GetCfgEventEntries (returns ARRAY[1..10] OF TcEventEntry).

#### Returns
**ARRAY[1..10] OF TcEventEntry** - s ARRAY[1..10] OF TcEventEntry).
</details>

## Properties

<details>
<summary><strong>p_bStaDisabled</strong> : bool</summary>

If true, the alarmcollector is disabled.

```st
PROPERTY p_bStaDisabled : bool
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaRaised</strong> : BOOL</summary>

An alarm is raised

```st
PROPERTY p_bStaRaised : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_eAlarmState</strong> : <a href="E_Alarm_Severity-%28DUT%29-GSBF_Common">E_Alarm_Severity</a></summary>

Highest active alarm state

```st
PROPERTY p_eAlarmState : E_Alarm_Severity
```

**Access:** Read

</details>

<details>
<summary><strong>p_nStaNrOfAlarmHandlers</strong> : UINT</summary>

Actual number of assigned alarm handlers to the list of alarm handlers

```st
PROPERTY p_nStaNrOfAlarmHandlers : UINT
```

**Access:** Read

</details>

<details>
<summary><strong>p_raitfAlarmHandlers</strong> : <a href="ITF_AlarmHandler-%28ITF%29-GSBF_Common">REFERENCE TO ARRAY[1..Param_Alarms.c_nMaxHandlersPerCollector] OF ITF_AlarmHandler</a></summary>

Reference to list of interfaces of alarm handlers

```st
PROPERTY p_raitfAlarmHandlers : REFERENCE TO ARRAY[1..Param_Alarms.c_nMaxHandlersPerCollector] OF ITF_AlarmHandler
```

**Access:** Read

</details>

