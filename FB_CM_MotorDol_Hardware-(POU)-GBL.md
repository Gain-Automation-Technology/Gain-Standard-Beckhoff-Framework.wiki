
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_CM_MotorDol_Hardware (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/_Hardware/FB_CM_MotorDol_Hardware.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/_Hardware/FB_CM_MotorDol_Hardware.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_MotorDol_Hardware {
        +m_AddHmi(): BOOL
        +p_itfFbForward
        +p_itfFbReverse
        +p_itfForward
    }

    class FB_Base {
    }

    FB_CM_MotorDol_Hardware --|> FB_Base : extends

    class ITF_CM_MotorDol_Hardware {
        <<interface>>
    }

    FB_CM_MotorDol_Hardware ..|> ITF_CM_MotorDol_Hardware : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_MotorDol_Hardware`


## Properties

<details>
<summary><strong>p_itfFbForward</strong></summary>

```st
PROPERTY p_itfFbForward
```

</details>

<details>
<summary><strong>p_itfFbReverse</strong></summary>

```st
PROPERTY p_itfFbReverse
```

</details>

<details>
<summary><strong>p_itfForward</strong></summary>

```st
PROPERTY p_itfForward
```

</details>

<details>
<summary><strong>p_itfReverse</strong></summary>

```st
PROPERTY p_itfReverse
```

</details>

<details>
<summary><strong>p_itfStart</strong></summary>

```st
PROPERTY p_itfStart
```

</details>

<details>
<summary><strong>p_itfThThermOk</strong></summary>

```st
PROPERTY p_itfThThermOk
```

</details>

