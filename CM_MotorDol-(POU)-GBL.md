# CM_MotorDol (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/CM_MotorDol.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/CM_MotorDol.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class CM_MotorDol {
        +m_AddHmi(): BOOL
        +p_itfAlarms
        +p_itfConfig
        +p_itfHardware
    }

    class CM_MotorDol_Base {
    }

    CM_MotorDol --|> CM_MotorDol_Base : extends

    class ITF_CM_MotorDol {
        <<interface>>
    }

    CM_MotorDol ..|> ITF_CM_MotorDol : implements
```

## Relationships

### Inheritance/Extension

- Extends: [CM_MotorDol_Base](CM_MotorDol_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_MotorDol`

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfConfig` |`ITF_CM_MotorDol_Config`| `s_fbConfig` | Configuration struct as an interface |
| `s_fbConfig` |`FB_CM_MotorDol_Config`| `` |  |
| `s_itfStatistics` |`ITF_CM_MotorDol_Base_Statistics`| `s_fbStatistics` | Statistics |
| `s_fbStatistics` |`FB_CM_MotorDol_Base_Statistics`| `` |  |
| `s_fbAlarms` |`FB_CM_MotorDol_Alarms`| `` |  |
| `s_fbHardware` |`FB_CM_MotorDol_Hardware`| `` |  |


## Methods

<details>
<summary><strong>_m_Alarms</strong></summary>

Monitor alarm conditions

</details>

<details>
<summary><strong>_m_Init</strong></summary>

Module initialization, set initial data.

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

Set statusses of the control module.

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

