# CM_Valve (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Valve/CM_Valve/CM_Valve.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Valve/CM_Valve/CM_Valve.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class CM_Valve {
        +m_AddHmi(): BOOL
        +p_itfAlarms
        +p_itfConfig
        +p_itfHardware
    }

    class CM_Valve_Base {
    }

    CM_Valve --|> CM_Valve_Base : extends

    class ITF_CM_Valve {
        <<interface>>
    }

    CM_Valve ..|> ITF_CM_Valve : implements
```

## Relationships

### Inheritance/Extension

- Extends: [CM_Valve_Base](CM_Valve_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_Valve`

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfConfig` |`ITF_CM_Valve_Config`| `s_fbConfig` | Configuration struct as an interface |
| `s_fbConfig` |`FB_CM_Valve_Config`| `` |  |
| `s_itfStatistics` |`ITF_CM_Valve_Statistics`| `s_fbStatistics` | Statistics |
| `s_fbStatistics` |`FB_CM_Valve_Statistics`| `` |  |
| `s_fbAlarms` |`FB_CM_Valve_Alarms`| `` |  |
| `s_fbHardware` |`FB_CM_Valve_Hardware`| `` |  |


## Methods

<details>
<summary><strong>_m_Alarms</strong></summary>

Monitor alarm conditions.

</details>

<details>
<summary><strong>_m_Init</strong></summary>

Initialization, set initial data.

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

## Properties

<details>
<summary><strong>p_itfAlarms</strong></summary>

```st
PROPERTY p_itfAlarms
```

</details>

<details>
<summary><strong>p_itfConfig</strong></summary>

```st
PROPERTY p_itfConfig
```

</details>

<details>
<summary><strong>p_itfHardware</strong></summary>

```st
PROPERTY p_itfHardware
```

</details>

<details>
<summary><strong>p_itfStatistics</strong></summary>

```st
PROPERTY p_itfStatistics
```

</details>

