
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_CM_Encoder_Base_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_Encoder_Base/_Config/FB_CM_Encoder_Base_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/CM_Encoder_Base/_Config/FB_CM_Encoder_Base_Config.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_Encoder_Base_Config {
        +m_AddHmi(): BOOL
        +p_bEnableCalibration
        +p_eAxisType
        +p_fSetReferencePos
    }

    class FB_CM_Base_Config {
    }

    FB_CM_Encoder_Base_Config --|> FB_CM_Base_Config : extends

    class ITF_CM_Encoder_Base_Config {
        <<interface>>
    }

    FB_CM_Encoder_Base_Config ..|> ITF_CM_Encoder_Base_Config : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Base_Config](FB_CM_Base_Config-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_Encoder_Base_Config`


## Properties

<details>
<summary><strong>p_bEnableCalibration</strong></summary>

```st
PROPERTY p_bEnableCalibration
```

</details>

<details>
<summary><strong>p_eAxisType</strong></summary>

```st
PROPERTY p_eAxisType
```

</details>

<details>
<summary><strong>p_fSetReferencePos</strong></summary>

```st
PROPERTY p_fSetReferencePos
```

</details>

<details>
<summary><strong>p_itfAlmAxis</strong></summary>

```st
PROPERTY p_itfAlmAxis
```

</details>

<details>
<summary><strong>p_itfAlmServoCommand</strong></summary>

```st
PROPERTY p_itfAlmServoCommand
```

</details>

<details>
<summary><strong>p_itfAlmWriteEncoderOffset</strong></summary>

```st
PROPERTY p_itfAlmWriteEncoderOffset
```

</details>

