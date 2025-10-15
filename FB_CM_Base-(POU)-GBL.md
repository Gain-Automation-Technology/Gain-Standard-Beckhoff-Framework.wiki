# FB_CM_Base (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Base/FB_CM_Base.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Base/FB_CM_Base.TcPOU)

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
    class FB_CM_Base {
        +i_bReqEnable: BOOL = FALSE
        +i_bReqReset: BOOL
        +i_bAlwManualCtrl: BOOL = FALSE
        +i_bReqSimulationOn: BOOL = FALSE
        +i_itfAlarmCollector_Parent: ITF_AlarmCollector_Connector
        +q_bStaEnabled: BOOL
        +q_stStaAlarms_CollectedAction: ST_AlarmCollector_ActionStates
        +m_AddHmi()
        +m_Main()
        +p_bAlwManualCtrl
        +p_bStaEnable
        +p_itfAlarmCollector
    }

    class FB_Base {
    }

    FB_CM_Base --|> FB_Base : extends

    class ITF_CM_Base {
        <<interface>>
    }

    FB_CM_Base ..|> ITF_CM_Base : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_Base`

## 🔗 Related Components

This component uses the following components:

- `FB_AlarmCollector`
- `FB_Simulation`
- `ITF_AlarmCollector_Connector`
- `ITF_Hmi_Base`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqEnable` |`BOOL`| `FALSE` | Request to enable the module. When not enabled then all actions and alarms are disabled. |
| `i_bReqReset` |`BOOL`| `` | Request reset of all alarms. |
| `i_bAlwManualCtrl` |`BOOL`| `FALSE` | Allow manual control from HMI block |
| `i_bReqSimulationOn` |`BOOL`| `FALSE` | Request simulation, no hardware used/needed |
| `i_itfAlarmCollector_Parent` |`ITF_AlarmCollector_Connector`| `` | Interface of the parent alarm collector |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaEnabled` |`BOOL`| `` | Modules and alarms enabled |
| `q_stStaAlarms_CollectedAction` |[ST_AlarmCollector_ActionStates](ST_AlarmCollector_ActionStates-%28DUT%29-GBL)| `` | Collected state of alarm handlers and child alarm collectors |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bReqResetAlarms` |`BOOL`| `` |  |
| `s_itfHmi` |`ITF_Hmi_Base`| `` |  |
| `s_fbAlarmCollector` |`FB_AlarmCollector`| `` | Alarm control |
| `s_fbSimulation` |`FB_Simulation`| `` | Simulation statusses |


## Methods

<details>
<summary><strong>_m_Alarms</strong></summary>

Monitor alarm conditions.

</details>

<details>
<summary><strong>_m_Init</strong></summary>

Module initialization, set initial data.

</details>

<details>
<summary><strong>_m_Inputs</strong></summary>

Read hardware and module inputs. If applicable, apply filtering, scaling and/or conversion to local variables.

</details>

<details>
<summary><strong>_m_Logic</strong></summary>

Handle the internal logic of the control module.

</details>

<details>
<summary><strong>_m_Outputs</strong></summary>

Set hardware and module outputs.

</details>

<details>
<summary><strong>_m_Statistics</strong></summary>

Update statistical data.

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
<summary><strong>p_bAlwManualCtrl</strong></summary>

```st
PROPERTY p_bAlwManualCtrl
```

</details>

<details>
<summary><strong>p_bStaEnable</strong></summary>

```st
PROPERTY p_bStaEnable
```

</details>

<details>
<summary><strong>p_itfAlarmCollector</strong></summary>

```st
PROPERTY p_itfAlarmCollector
```

</details>

