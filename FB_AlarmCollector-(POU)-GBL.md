# FB_AlarmCollector (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/AlarmManagement/AlarmCollector/FB_AlarmCollector.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/1_Management_Layer/AlarmManagement/AlarmCollector/FB_AlarmCollector.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Locals](#locals)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_AlarmCollector {
        +i_bReqEnable: BOOL = TRUE
        +i_bReqReset: BOOL
        +i_itfAlarmCollector_Parent: ITF_AlarmCollector
        +q_bReqReset: BOOL
        +q_bOsrReset: BOOL
        +q_bOsfReset: BOOL
        +m_AddAlarmCollector() BOOL
        +m_AddAlarmHandler() BOOL
        +m_CmdClear()
        +m_GetActiveAlarms() UINT
        +m_GetCfgEventEntries() ARRAY[1..10] OF TcEventEntry
        +m_Main()
        +m_AddHmi(): BOOL
        +p_bStaDisabled
        +p_bStaRaised
        +p_eAlarmState
    }

    class FB_BaseExt {
    }

    FB_AlarmCollector --|> FB_BaseExt : extends

    class ITF_AlarmCollector {
        <<interface>>
    }

    FB_AlarmCollector ..|> ITF_AlarmCollector : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt](FB_BaseExt-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_AlarmCollector`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqEnable` |`BOOL`| `TRUE` | Enable (1 = enabled) |
| `i_bReqReset` |`BOOL`| `` | Reset message (1 = reset) |
| `i_itfAlarmCollector_Parent` |`ITF_AlarmCollector`| `` | Interface to parent alarm collector |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bReqReset` |`BOOL`| `` |  |
| `q_bOsrReset` |`BOOL`| `` |  |
| `q_bOsfReset` |`BOOL`| `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bStaRaised` |`BOOL`| `` |  |
| `s_eAlarmState` |[E_Alarm_Severity](E_Alarm_Severity-%28DUT%29-GBL)| `` |  |
| `s_OsrCmdReset` |`R_TRIG`| `` |  |
| `s_OsfCmdReset` |`F_TRIG`| `` |  |
| `s_tpReset` |`TP`| `` |  |
| `s_aitfAlarmHandlerList` |`ARRAY[1..Param_Alarms.c_nMaxHandlersPerCollector] OF ITF_AlarmHandler`| `` | List of AlarmHandlers |
| `s_nAlarmHandlerList_Nr` |`UINT`| `0` |  |
| `s_aitfAlarmCollectorList` |`ARRAY[1..Param_Alarms.c_nMaxChildCollectorsPerCollector] OF ITF_AlarmCollector`| `` | List of AlarmCollectors |
| `s_nAlarmCollectorList_Nr` |`UINT`| `0` |  |
| `s_stCfgEventEntry` |`TcEventEntry`| `` |  |


## Methods

<details>
<summary><strong>_m_CmdResetAlarmHandlers</strong> → BOOL</summary>

Send reset command to all connected alarm handlers

#### Returns
**BOOL**

</details>

<details>
<summary><strong>_m_Init</strong></summary>

Initialize component

</details>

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

## Properties

<details>
<summary><strong>p_bStaDisabled</strong></summary>

```st
PROPERTY p_bStaDisabled
```

</details>

<details>
<summary><strong>p_bStaRaised</strong></summary>

```st
PROPERTY p_bStaRaised
```

</details>

<details>
<summary><strong>p_eAlarmState</strong></summary>

```st
PROPERTY p_eAlarmState
```

</details>

<details>
<summary><strong>p_nStaNrOfAlarmHandlers</strong></summary>

```st
PROPERTY p_nStaNrOfAlarmHandlers
```

</details>

<details>
<summary><strong>p_raitfAlarmHandlers</strong></summary>

```st
PROPERTY p_raitfAlarmHandlers
```

</details>

<details>
<summary><strong>p_stCfgEventEntry</strong></summary>

```st
PROPERTY p_stCfgEventEntry
```

</details>

