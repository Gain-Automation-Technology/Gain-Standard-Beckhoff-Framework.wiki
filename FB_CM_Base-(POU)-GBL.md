# FB_CM_Base (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Base/FB_CM_Base.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Base/FB_CM_Base.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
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
        +i_bReqSimulation: BOOL = FALSE
        +i_itfAlarmCollector_Parent: ITF_AlarmCollector
        +m_AddHmi()
        +m_Main()
        +p_bAlwManualCtrl
        +p_bStaEnable
        +p_eAlarmState
    }

    class FB_BaseExt {
    }

    FB_CM_Base --|> FB_BaseExt : extends

    class ITF_CM_Base {
        <<interface>>
    }

    FB_CM_Base ..|> ITF_CM_Base : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt](FB_BaseExt-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_Base`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqEnable` |`BOOL`| `FALSE` | Request to enable the module. When not enabled then all actions and alarms are disabled. |
| `i_bReqReset` |`BOOL`| `` | Request reset of all alarms. |
| `i_bAlwManualCtrl` |`BOOL`| `FALSE` | Allow manual control from HMI block |
| `i_bReqSimulation` |`BOOL`| `FALSE` | Request simulation, no hardware used/needed |
| `i_itfAlarmCollector_Parent` |`ITF_AlarmCollector`| `` | Interface of the parent alarm collector |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bReqResetAlarms` |`BOOL`| `` |  |
| `s_bReqSimulation` |`BOOL`| `` |  |
| `s_itfHmi` |`ITF_Hmi_Base`| `` |  |
| `s_itfConfig_CmBase` |`ITF_CM_Base_Config`| `s_fbConfig_CmBase` | Config |
| `s_fbConfig_CmBase` |`FB_CM_Base_Config`| `` |  |
| `s_itfStatistics_CmBase` |`ITF_CM_Base_Statistics`| `s_fbStatistics_CmBase` | Statistics |
| `s_fbStatistics_CmBase` |`FB_CM_Base_Statistics`| `` |  |
| `s_fbAlarmCollector` |`FB_AlarmCollector`| `` | Alarm control |


## Methods

<details>
<summary><strong>_m_Alarms</strong></summary>

Monitor alarm conditions.

</details>

<details>
<summary><strong>_m_InitInterfaces</strong> → BOOL;</summary>

Module initialization, set config interface.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfConfig` | `ITF_BaseExt_Config` | INPUT |  |
| `i_itfStatistics` | `ITF_BaseExt_Statistics` | INPUT |  |

#### Returns
**BOOL;**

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
<summary><strong>_m_States</strong></summary>

Handle the internal logic of the control module.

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
<summary><strong>p_eAlarmState</strong></summary>

```st
PROPERTY p_eAlarmState
```

</details>

<details>
<summary><strong>p_itfAlarmCollector</strong></summary>

```st
PROPERTY p_itfAlarmCollector
```

</details>

