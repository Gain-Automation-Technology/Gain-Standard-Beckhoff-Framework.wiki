
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_CM_ServoEL72XX_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_ServoEL72xx/_Config/FB_CM_ServoEL72XX_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/CM_ServoEL72xx/_Config/FB_CM_ServoEL72XX_Config.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_ServoEL72XX_Config {
        +m_AddHmi(): BOOL
        +p_bEnableManualReference
        +p_bMotorHasBrake
        +p_bReqPosAfterReference
    }

    class FB_CM_Servo_Base_Config {
    }

    FB_CM_ServoEL72XX_Config --|> FB_CM_Servo_Base_Config : extends

    class ITF_CM_ServoEL72XX_Config {
        <<interface>>
    }

    FB_CM_ServoEL72XX_Config ..|> ITF_CM_ServoEL72XX_Config : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Servo_Base_Config](FB_CM_Servo_Base_Config-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_ServoEL72XX_Config`


## Properties

<details>
<summary><strong>p_bEnableManualReference</strong></summary>

```st
PROPERTY p_bEnableManualReference
```

</details>

<details>
<summary><strong>p_bMotorHasBrake</strong></summary>

```st
PROPERTY p_bMotorHasBrake
```

</details>

<details>
<summary><strong>p_bReqPosAfterReference</strong></summary>

```st
PROPERTY p_bReqPosAfterReference
```

</details>

<details>
<summary><strong>p_eSetReferencetype</strong></summary>

```st
PROPERTY p_eSetReferencetype
```

</details>

<details>
<summary><strong>p_fReqPosAfterReference</strong></summary>

```st
PROPERTY p_fReqPosAfterReference
```

</details>

<details>
<summary><strong>p_fSetMaxRefDistance</strong></summary>

```st
PROPERTY p_fSetMaxRefDistance
```

</details>

<details>
<summary><strong>p_fSetMaxTorque</strong></summary>

```st
PROPERTY p_fSetMaxTorque
```

</details>

<details>
<summary><strong>p_fSetReferenceTorque</strong></summary>

```st
PROPERTY p_fSetReferenceTorque
```

</details>

<details>
<summary><strong>p_itfAlmNotRef</strong></summary>

```st
PROPERTY p_itfAlmNotRef
```

</details>

<details>
<summary><strong>p_itfAlmRefRunning</strong></summary>

```st
PROPERTY p_itfAlmRefRunning
```

</details>

<details>
<summary><strong>p_itfAlmRefToLong</strong></summary>

```st
PROPERTY p_itfAlmRefToLong
```

</details>

<details>
<summary><strong>p_itfAlmServoDrive</strong></summary>

```st
PROPERTY p_itfAlmServoDrive
```

</details>

<details>
<summary><strong>p_itfDtReference</strong></summary>

```st
PROPERTY p_itfDtReference
```

</details>

<details>
<summary><strong>p_tmReferenceTimeOut</strong></summary>

```st
PROPERTY p_tmReferenceTimeOut
```

</details>

