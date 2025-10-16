
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_CM_ServoEL72xx_Hardware (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_ServoEL72xx/_Hardware/FB_CM_ServoEL72xx_Hardware.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/CM_ServoEL72xx/_Hardware/FB_CM_ServoEL72xx_Hardware.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_ServoEL72xx_Hardware {
        +m_AddHmi(): BOOL
        +p_itfDtReference
        +p_nDriveDiagCode
        +p_nSetTorque
    }

    class FB_Base {
    }

    FB_CM_ServoEL72xx_Hardware --|> FB_Base : extends

    class ITF_CM_ServoEL72xx_Hardware {
        <<interface>>
    }

    FB_CM_ServoEL72xx_Hardware ..|> ITF_CM_ServoEL72xx_Hardware : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_ServoEL72xx_Hardware`


## Methods

<details>
<summary><strong>_m_Init</strong></summary>

Initialization, set initial data.

</details>

## Properties

<details>
<summary><strong>p_itfDtReference</strong></summary>

```st
PROPERTY p_itfDtReference
```

</details>

<details>
<summary><strong>p_nDriveDiagCode</strong></summary>

```st
PROPERTY p_nDriveDiagCode
```

</details>

<details>
<summary><strong>p_nSetTorque</strong></summary>

```st
PROPERTY p_nSetTorque
```

</details>

