# FB_AlarmManager (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/AlarmManagement/AlarmManager/FB_AlarmManager.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/1_Management_Layer/AlarmManagement/AlarmManager/FB_AlarmManager.TcPOU)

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
    class FB_AlarmManager {
        +i_bCmdResetFromHmi: BOOL
        +i_bStaResettableAlarmActive: BOOL
        +q_bCmdReset: BOOL
        +q_astList: ARRAY[1..Param_Alarms.c_nMaxNrOfListEntries] OF ST_AlarmManager_ListEntry
        +m_AddAlarmCollector() BOOL
        +m_AddAlarmHandler() BOOL
        +m_Main()
        +m_UpdateStateByAlarmHandler() BOOL
        +m_UpdateStateByChildAlarmCollector() BOOL
        +m_AddHmi(): BOOL
        +p_bStaDisabled
        +p_rstConfig
    }

    class FB_Base {
    }

    FB_AlarmManager --|> FB_Base : extends

    class ITF_AlarmCollector_Connector {
        <<interface>>
    }

    FB_AlarmManager ..|> ITF_AlarmCollector_Connector : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_AlarmCollector_Connector`

## Related Components

This POU uses the following components:- `FB_AlarmHandler`- `ST_AlarmHandler_Config`- `ST_AlarmManager_Config`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bCmdResetFromHmi` |`BOOL`| `` | Input from HMI function for alarm reset command. |
| `i_bStaResettableAlarmActive` |`BOOL`| `` | Input from highest alarm collectors that a resettable alarm is active. |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bCmdReset` |`BOOL`| `` |  |
| `q_astList` |`ARRAY[1..Param_Alarms.c_nMaxNrOfListEntries] OF ST_AlarmManager_ListEntry`| `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_stConfig` |[ST_AlarmManager_Config](ST_AlarmManager_Config-%28DUT%29-GBL)| `` | Config Struct |
| `s_fbDiBtnReset` |`ARRAY[1..Param_Alarms.c_nAlarmManager_MaxNrOfResetBtn] OF FB_DigitalInput`| `` | Reset buttons |
| `s_fbDoResetLight` |`ARRAY[1..Param_Alarms.c_nAlarmManager_MaxNrOfResetBtn] OF FB_DigitalOutput`| `` | Light in reset button |
| `s_nIndex` |`INT`| `` |  |
| `s_bCmdResetFromDebug` |`BOOL`| `` |  |
| `s_bCmdResetFromHW` |`BOOL`| `` |  |
| `s_tpResetPulse` |`TP`| `` |  |
| `s_nIndexList` |`UINT`| `` | Alarm list |
| `s_astList_Build` |`ARRAY[1..Param_Alarms.c_nMaxNrOfListEntries] OF ST_AlarmManager_ListEntry`| `` |  |
| `s_fbAlmProgramErrorActive` |`FB_AlarmHandler`| `` |  |
| `s_stAlmProgramErrorActive` |[ST_AlarmHandler_Config](ST_AlarmHandler_Config-%28DUT%29-GBL)| `(nIDnr := 1, stEventEntry := TC_EVENTS.ec_GBL_Alarms.FB_AlarmManager_AlmProgramErrorActive)` | Alarmhandler for Thermal contacts |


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
<summary><strong>_m_Inputs</strong></summary>

Read hardware and module inputs. If applicable, apply filtering, scaling and/or conversion to local variables.

</details>

<details>
<summary><strong>_m_Logic_ResetButtons</strong></summary>

Logic for reaset alarm command from hardware. When one of the hardware reset buttons are pressed then the command is set for the reset alarm command

</details>

<details>
<summary><strong>_m_Logic_ResetLight</strong></summary>

Set reset light output. s_fbDoResetLight is active when a resettable alarm is and the 2Hz pulse is active.
Overwrite this method te create another logic for s_fbDoResetLight

</details>

<details>
<summary><strong>_m_Outputs</strong></summary>

Set hardware and module outputs.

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
<summary><strong>m_Main</strong></summary>

Main method of the Manager.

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
<summary><strong>p_rstConfig</strong></summary>

```st
PROPERTY p_rstConfig : REFERENCE TO ST_AlarmManager_Config
```

</details>

