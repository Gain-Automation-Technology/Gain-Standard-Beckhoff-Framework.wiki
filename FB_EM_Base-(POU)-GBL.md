# FB_EM_Base (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/3_Equipment_Modules/Base/FB_EM_Base.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/3_Equipment_Modules/Base/FB_EM_Base.TcPOU)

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
    class FB_EM_Base {
        +i_bReqEnable: BOOL
        +i_bReqReset: BOOL
        +i_bStaSafetyOk: BOOL
        +i_bReqSimulationOn: BOOL = FALSE
        +i_itfPackML_Parent: ITF_PackML_Parent
        +i_itfAlarmCollector_Parent: ITF_AlarmCollector_Connector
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

    FB_EM_Base --|> FB_Base : extends

    class ITF_EM_Base {
        <<interface>>
    }

    FB_EM_Base ..|> ITF_EM_Base : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_EM_Base`

## Related Components

This POU uses the following components:- `E_LogSeverity`- `FB_AlarmCollector`- `FB_PackML`- `FB_Simulation`- `ITF_AlarmCollector_Connector`- `ITF_Hmi_Base`- `ITF_PackML_Parent`- `ST_AlarmCollector_Config`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqEnable` |`BOOL`| `` | Request to enable the module |
| `i_bReqReset` |`BOOL`| `` | Request reset of all alarms etc.. |
| `i_bStaSafetyOk` |`BOOL`| `` | Emergencystops are Ok |
| `i_bReqSimulationOn` |`BOOL`| `FALSE` | Request simulation, no hardware used/needed |
| `i_itfPackML_Parent` |`ITF_PackML_Parent`| `` | Interface to the parent Omac PackML |
| `i_itfAlarmCollector_Parent` |`ITF_AlarmCollector_Connector`| `` | Interface of the parent alarm collector |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaEnabled` |`BOOL`| `` |  |
| `q_stStaAlarms_CollectedAction` |[ST_AlarmCollector_ActionStates](ST_AlarmCollector_ActionStates-%28DUT%29-GBL)| `` | Collected state of alarm handlers and child alarm collectors |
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

Monitor alarms (based on logic/process variables).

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

Read hardware and module inputs. If applicable, apply filtering, scaling and/or conversion to local variables.

</details>

<details>
<summary><strong>_m_Logic</strong></summary>

Handle the internal logic of the equipment module, including the PackML state sequencer.

</details>

<details>
<summary><strong>_m_Modules</strong></summary>

Call sub-modules (equipment and/or control modules).

</details>

<details>
<summary><strong>_m_Outputs</strong></summary>

Set hardware and module outputs.

</details>

<details>
<summary><strong>_m_PackML_Logic</strong></summary>

Handle the internal logic of the equipment module, including the PackML state sequencer.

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
PROPERTY p_bStaEnable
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

