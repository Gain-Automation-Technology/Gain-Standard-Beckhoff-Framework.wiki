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
        +i_bReqEnable: BOOL
        +i_bReqReset: BOOL
        +i_itfAlarmCollector_Parent: ITF_AlarmCollector_Connector
        +i_stConfig: ST_AlarmCollector_Config
        +q_stStaAlarms_CollectedAction: ST_AlarmCollector_ActionStates
        +q_stStaAlarms_CollectedActionSubstituted: ST_AlarmCollector_ActionStates
        +q_stStaAlarms_CollectedActionToPackML: ST_AlarmCollector_ActionStates
        +q_astList: ARRAY[1..Param_Alarms.c_nMaxNrOfListEntries] OF ST_AlarmManager_ListEntry
        +q_bStaAlarmActive: BOOL
        +q_bReqReset: BOOL
        +q_bOsrReset: BOOL
        +q_bOsfReset: BOOL
        +m_AddAlarmCollector() BOOL
        +m_AddAlarmHandler() BOOL
        +m_CmdReset()
        +m_Main()
        +m_UpdateStateByAlarmHandler() BOOL
        +m_UpdateStateByChildAlarmCollector() BOOL
        +m_AddHmi(): BOOL
        +p_bStaDisabled
        +p_itfAlarmHandlers
        +p_nStaNrOfAlarmHandlers
    }

    class FB_Base {
    }

    FB_AlarmCollector --|> FB_Base : extends

    class ITF_AlarmCollector_Connector {
        <<interface>>
    }

    FB_AlarmCollector ..|> ITF_AlarmCollector_Connector : implements

    class ITF_AlarmCollector {
        <<interface>>
    }

    FB_AlarmCollector ..|> ITF_AlarmCollector : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_AlarmCollector_Connector`, `ITF_AlarmCollector`

## Related Components

This POU uses the following components:- `ITF_AlarmCollector_Connector`- `ST_AlarmCollectedState`- `ST_AlarmCollector_Config`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqEnable` |`BOOL`| `` | Enable (1 = enabled) |
| `i_bReqReset` |`BOOL`| `` | Reset message (1 = reset) |
| `i_itfAlarmCollector_Parent` |`ITF_AlarmCollector_Connector`| `` | Interface to parent alarm collector |
| `i_stConfig` |[ST_AlarmCollector_Config](ST_AlarmCollector_Config-%28DUT%29-GBL)| `` |  |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_stStaAlarms_CollectedAction` |[ST_AlarmCollector_ActionStates](ST_AlarmCollector_ActionStates-%28DUT%29-GBL)| `` |  |
| `q_stStaAlarms_CollectedActionSubstituted` |[ST_AlarmCollector_ActionStates](ST_AlarmCollector_ActionStates-%28DUT%29-GBL)| `` |  |
| `q_stStaAlarms_CollectedActionToPackML` |[ST_AlarmCollector_ActionStates](ST_AlarmCollector_ActionStates-%28DUT%29-GBL)| `` |  |
| `q_astList` |`ARRAY[1..Param_Alarms.c_nMaxNrOfListEntries] OF ST_AlarmManager_ListEntry`| `` |  |
| `q_bStaAlarmActive` |`BOOL`| `` |  |
| `q_bReqReset` |`BOOL`| `` |  |
| `q_bOsrReset` |`BOOL`| `` |  |
| `q_bOsfReset` |`BOOL`| `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bReqReset` |`BOOL`| `` |  |
| `s_nIndex` |`UINT`| `` |  |
| `s_bStaAlarmActive` |`BOOL`| `` |  |
| `s_nIndexList` |`UINT`| `` |  |
| `s_astList_Build` |`ARRAY[1..Param_Alarms.c_nMaxNrOfListEntries] OF ST_AlarmManager_ListEntry`| `` |  |
| `s_OsrCmdReset` |`R_TRIG`| `` |  |
| `s_OsfCmdReset` |`F_TRIG`| `` |  |
| `s_stStaAlarmCollected` |[ST_AlarmCollectedState](ST_AlarmCollectedState-%28DUT%29-GBL)| `` | Statusses of collected alarms |
| `s_aitfAlarmHandlerList` |`ARRAY[1..c_nMaxHandlersPerCollector] OF ITF_AlarmHandler`| `` | List of AlarmHandlers |
| `s_nAlarmHandlerList_Nr` |`UINT`| `0` |  |
| `s_aitfAlarmCollectorList` |`ARRAY[1..c_nMaxChildCollectorsPerCollector] OF ITF_AlarmCollector`| `` | List of AlarmCollectors |
| `s_nAlarmCollectorList_Nr` |`UINT`| `0` |  |


## Methods

<details>
<summary><strong>_m_AddAlarmToList</strong> → BOOL</summary>

Method to raise the status alarm active state in the alarm collector by an alarm handler

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfAlarmHandler` | `ITF_AlarmHandler` | INPUT |  |

#### Returns
**BOOL**

</details>

<details>
<summary><strong>_m_CmdResetAlarmCollectors</strong> → BOOL</summary>

Send reset command to all child alarm collectors

#### Returns
**BOOL**

</details>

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
<summary><strong>_m_SubstituteAction</strong></summary>

Substitute Alarm action for parent PackML

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_eActionName` | `E_Alarm_Actions` | INPUT |  |
| `i_rbStaAction` | `REFERENCE TO BOOL` | INPUT |  |
| `i_eConfigSubstituteActionForPackML` | `E_Alarm_Actions` | INPUT |  |
| `i_rstStaAlarmCollected_CombinedSubstituted_Actions` | `REFERENCE TO ST_AlarmCollector_ActionStates` | INPUT |  |

</details>

<details>
<summary><strong>_m_SubstituteActions</strong> → BOOL</summary>

Substitute Alarm actions for parent PackML

#### Returns
**BOOL**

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
<summary><strong>m_CmdReset</strong></summary>

Methode to reset the alarm

</details>

<details>
<summary><strong>m_Main</strong></summary>

Main method of the Alarm collector

</details>

<details>
<summary><strong>m_UpdateStateByAlarmHandler</strong> → BOOL</summary>

Method to raise the status alarm active state in the alarm collector by an alarm handler

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfAlarmHandler` | `ITF_AlarmHandler` | INPUT |  |

#### Returns
**BOOL**

</details>

<details>
<summary><strong>m_UpdateStateByChildAlarmCollector</strong> → BOOL</summary>

Method to raise the status alarm active state in the alarm collector by a child alarm collector

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfChildAlarmCollector` | `ITF_AlarmCollector` | INPUT |  |

#### Returns
**BOOL**

</details>

## Properties

<details>
<summary><strong>p_bStaDisabled</strong></summary>

```st
PROPERTY p_bStaDisabled
```

</details>

<details>
<summary><strong>p_itfAlarmHandlers</strong></summary>

```st
PROPERTY p_itfAlarmHandlers
```

</details>

<details>
<summary><strong>p_nStaNrOfAlarmHandlers</strong></summary>

```st
PROPERTY p_nStaNrOfAlarmHandlers
```

</details>

<details>
<summary><strong>p_rstConfig</strong></summary>

```st
PROPERTY p_rstConfig
```

</details>

<details>
<summary><strong>p_stStaAlarmCollectedState</strong></summary>

```st
PROPERTY p_stStaAlarmCollectedState
```

</details>

