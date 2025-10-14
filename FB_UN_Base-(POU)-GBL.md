# FB_UN_Base (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/2_Units/Base/FB_UN_Base.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/2_Units/Base/FB_UN_Base.TcPOU)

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
    class FB_UN_Base {
        +i_bReqEnable: BOOL
        +i_bReqReset: BOOL
        +i_bReqSimulationOn: BOOL = FALSE
        +i_itfAlarmManager: ITF_AlarmCollector_Connector
        +i_stPackML_Command: ST_PackML_Command
        +i_itfPackML_StatusManager: ITF_PackML_StatusManager
        +q_bStaEnabled: BOOL
        +q_stStaAlarms_CollectedAction: ST_AlarmCollector_ActionStates
        +q_stStaPackML: ST_PackML_Status
        +m_AddHmi()
        +m_Main()
        +p_bStaEnable
        +p_bStaSimulation_On
        +p_itfAlarmCollector
    }

    class FB_Base {
    }

    FB_UN_Base --|> FB_Base : extends

    class ITF_UN_Base {
        <<interface>>
    }

    FB_UN_Base ..|> ITF_UN_Base : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_UN_Base`

## Related Components

This POU uses the following components:- `E_LogSeverity`- `FB_AlarmCollector`- `FB_PackML`- `FB_Simulation`- `ITF_AlarmCollector_Connector`- `ITF_Hmi_Base`- `ITF_PackML_StatusManager`- `ST_AlarmCollector_Config`- `ST_PackML_Command`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqEnable` |`BOOL`| `` |  |
| `i_bReqReset` |`BOOL`| `` | Reset command, for example, from the FB_AlarmManager |
| `i_bReqSimulationOn` |`BOOL`| `FALSE` | Request simulation, no hardware used/needed |
| `i_itfAlarmManager` |`ITF_AlarmCollector_Connector`| `` | Interface of the alarm list manager |
| `i_stPackML_Command` |[ST_PackML_Command](ST_PackML_Command-%28DUT%29-GBL)| `` |  |
| `i_itfPackML_StatusManager` |`ITF_PackML_StatusManager`| `` |  |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaEnabled` |`BOOL`| `` |  |
| `q_stStaAlarms_CollectedAction` |[ST_AlarmCollector_ActionStates](ST_AlarmCollector_ActionStates-%28DUT%29-GBL)| `` | Alarm control |
| `q_stStaPackML` |[ST_PackML_Status](ST_PackML_Status-%28DUT%29-GBL)| `` | PackML |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bStaEnable` |`BOOL`| `` |  |
| `s_itfHmi` |`ITF_Hmi_Base`| `` | Hmi connection |
| `s_bAlwManualControl` |`BOOL`| `` |  |
| `s_fbAlarmCollector` |`FB_AlarmCollector`| `` | Alarm control |
| `s_stAlarmCollector_Config` |[ST_AlarmCollector_Config](ST_AlarmCollector_Config-%28DUT%29-GBL)| `` |  |
| `s_bReqAlarmCollector_Enable` |`BOOL`| `TRUE` |  |
| `s_fbPackML` |`FB_PackML`| `` | PackML control |
| `s_bCmdLogging_OverrideDefaultSeverity` |`BOOL`| `` | Want to change logging severity for this EM only? Set this value to TRUE and... |
| `s_eLogging_SeverityLocal` |[E_LogSeverity](E_LogSeverity-%28DUT%29-GBL)| `` | Set this to the wanted logging level |
| `s_eLogging_SeverityDefault` |[E_LogSeverity](E_LogSeverity-%28DUT%29-GBL)| `` | Do not write this variable |
| `s_fbSimulation` |`FB_Simulation`| `` | Simulation statusses |


## Methods

<details>
<summary><strong>_m_Aborted</strong> → BOOL // Return state complete when state is ready</summary>

Aborted

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdRestart` | `BOOL` | INPUT |  |
| `i_eActMode` | `E_PackML_Mode` | INPUT |  |

#### Returns
**BOOL // Return state complete when state is ready**

</details>

<details>
<summary><strong>_m_Aborting</strong> → BOOL // Return state complete when state is ready</summary>

Aborting

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdRestart` | `BOOL` | INPUT |  |
| `i_eActMode` | `E_PackML_Mode` | INPUT |  |

#### Returns
**BOOL // Return state complete when state is ready**

</details>

<details>
<summary><strong>_m_Alarms</strong></summary>

Collect alarm conditions from sub-modules.

</details>

<details>
<summary><strong>_m_Clearing</strong> → BOOL // Return state complete when state is ready</summary>

Clearing

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdRestart` | `BOOL` | INPUT |  |
| `i_eActMode` | `E_PackML_Mode` | INPUT |  |

#### Returns
**BOOL // Return state complete when state is ready**

</details>

<details>
<summary><strong>_m_Completed</strong> → BOOL // Return state complete when state is ready</summary>

Completed

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdRestart` | `BOOL` | INPUT |  |
| `i_eActMode` | `E_PackML_Mode` | INPUT |  |

#### Returns
**BOOL // Return state complete when state is ready**

</details>

<details>
<summary><strong>_m_Completing</strong> → BOOL // Return state complete when state is ready</summary>

Completing

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdRestart` | `BOOL` | INPUT |  |
| `i_eActMode` | `E_PackML_Mode` | INPUT |  |

#### Returns
**BOOL // Return state complete when state is ready**

</details>

<details>
<summary><strong>_m_Execute</strong> → BOOL // Return state complete when state is ready</summary>

Execute operation

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdRestart` | `BOOL` | INPUT |  |
| `i_eActMode` | `E_PackML_Mode` | INPUT |  |

#### Returns
**BOOL // Return state complete when state is ready**

</details>

<details>
<summary><strong>_m_Held</strong> → BOOL // Return state complete when state is ready</summary>

Held

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdRestart` | `BOOL` | INPUT |  |
| `i_eActMode` | `E_PackML_Mode` | INPUT |  |

#### Returns
**BOOL // Return state complete when state is ready**

</details>

<details>
<summary><strong>_m_Holding</strong> → BOOL // Return state complete when state is ready</summary>

Holding

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdRestart` | `BOOL` | INPUT |  |
| `i_eActMode` | `E_PackML_Mode` | INPUT |  |

#### Returns
**BOOL // Return state complete when state is ready**

</details>

<details>
<summary><strong>_m_Idle</strong> → BOOL // Return state complete when state is ready</summary>

Idle

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdRestart` | `BOOL` | INPUT |  |
| `i_eActMode` | `E_PackML_Mode` | INPUT |  |

#### Returns
**BOOL // Return state complete when state is ready**

</details>

<details>
<summary><strong>_m_Inputs</strong></summary>

Process unit inputs.

</details>

<details>
<summary><strong>_m_Logic</strong></summary>

Handle the internal logic of the unit, including the PackML state sequencer.

</details>

<details>
<summary><strong>_m_Modules</strong></summary>

Call sub-modules (equipment and/or control modules).

</details>

<details>
<summary><strong>_m_Outputs</strong></summary>

Process unit outputs.

</details>

<details>
<summary><strong>_m_PackML_Logic</strong></summary>

Handle the internal logic of the unit, including the PackML state sequencer.

</details>

<details>
<summary><strong>_m_Resetting</strong> → BOOL // Return state complete when state is ready</summary>

Resetting

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdRestart` | `BOOL` | INPUT |  |
| `i_eActMode` | `E_PackML_Mode` | INPUT |  |

#### Returns
**BOOL // Return state complete when state is ready**

</details>

<details>
<summary><strong>_m_Starting</strong> → BOOL // Return state complete when state is ready</summary>

Starting

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdRestart` | `BOOL` | INPUT |  |
| `i_eActMode` | `E_PackML_Mode` | INPUT |  |

#### Returns
**BOOL // Return state complete when state is ready**

</details>

<details>
<summary><strong>_m_Statistics</strong></summary>

Update statistical data.

</details>

<details>
<summary><strong>_m_Stopped</strong> → BOOL // Return state complete when state is ready</summary>

Stopped

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdRestart` | `BOOL` | INPUT |  |
| `i_eActMode` | `E_PackML_Mode` | INPUT |  |

#### Returns
**BOOL // Return state complete when state is ready**

</details>

<details>
<summary><strong>_m_Stopping</strong> → BOOL // Return state complete when state is ready</summary>

Stopping

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdRestart` | `BOOL` | INPUT |  |
| `i_eActMode` | `E_PackML_Mode` | INPUT |  |

#### Returns
**BOOL // Return state complete when state is ready**

</details>

<details>
<summary><strong>_m_Suspended</strong> → BOOL // Return state complete when state is ready</summary>

Suspended

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdRestart` | `BOOL` | INPUT |  |
| `i_eActMode` | `E_PackML_Mode` | INPUT |  |

#### Returns
**BOOL // Return state complete when state is ready**

</details>

<details>
<summary><strong>_m_Suspending</strong> → BOOL // Return state complete when state is ready</summary>

Suspending

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdRestart` | `BOOL` | INPUT |  |
| `i_eActMode` | `E_PackML_Mode` | INPUT |  |

#### Returns
**BOOL // Return state complete when state is ready**

</details>

<details>
<summary><strong>_m_Unholding</strong> → BOOL // Return state complete when state is ready</summary>

Unholding

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdRestart` | `BOOL` | INPUT |  |
| `i_eActMode` | `E_PackML_Mode` | INPUT |  |

#### Returns
**BOOL // Return state complete when state is ready**

</details>

<details>
<summary><strong>_m_Unsuspending</strong> → BOOL // Return state complete when state is ready</summary>

Unsuspending

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdRestart` | `BOOL` | INPUT |  |
| `i_eActMode` | `E_PackML_Mode` | INPUT |  |

#### Returns
**BOOL // Return state complete when state is ready**

</details>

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

## Properties

<details>
<summary><strong>p_bStaEnable</strong></summary>

```st
PROPERTY p_bStaEnable : BOOL
```

</details>

<details>
<summary><strong>p_bStaSimulation_On</strong></summary>

```st
PROPERTY p_bStaSimulation_On : BOOL
```

</details>

<details>
<summary><strong>p_itfAlarmCollector</strong></summary>

```st
PROPERTY p_itfAlarmCollector
```

</details>

<details>
<summary><strong>p_rstStaPackML</strong></summary>

```st
PROPERTY p_rstStaPackML : REFERENCE TO ST_PackML_Status
```

</details>

