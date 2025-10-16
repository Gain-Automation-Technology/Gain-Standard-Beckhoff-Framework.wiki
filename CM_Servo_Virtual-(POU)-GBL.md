
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# CM_Servo_Virtual (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_Servo_Virtual/CM_Servo_Virtual.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/CM_Servo_Virtual/CM_Servo_Virtual.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class CM_Servo_Virtual {
        +m_AddHmi(): BOOL
        +p_itfAlarms
        +p_itfConfig
        +p_itfHardware
    }

    class CM_Servo_Base {
    }

    CM_Servo_Virtual --|> CM_Servo_Base : extends

    class ITF_CM_Servo_Virtual {
        <<interface>>
    }

    CM_Servo_Virtual ..|> ITF_CM_Servo_Virtual : implements
```

## Relationships

### Inheritance/Extension

- Extends: [CM_Servo_Base](CM_Servo_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_Servo_Virtual`


## Methods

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

