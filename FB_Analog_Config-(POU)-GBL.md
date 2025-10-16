
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_Analog_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/_DUTs/FB_Analog_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/_DUTs/FB_Analog_Config.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_Analog_Config {
        +m_AddHmi(): BOOL
        +p_bLimitValToMinMax
        +p_fInMax
        +p_fInMin
    }

    class FB_Base {
    }

    FB_Analog_Config --|> FB_Base : extends

    class ITF_Analog_Config {
        <<interface>>
    }

    FB_Analog_Config ..|> ITF_Analog_Config : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_Analog_Config`


## Properties

<details>
<summary><strong>p_bLimitValToMinMax</strong></summary>

```st
PROPERTY p_bLimitValToMinMax
```

</details>

<details>
<summary><strong>p_fInMax</strong></summary>

```st
PROPERTY p_fInMax
```

</details>

<details>
<summary><strong>p_fInMin</strong></summary>

```st
PROPERTY p_fInMin
```

</details>

<details>
<summary><strong>p_fOutMax</strong></summary>

```st
PROPERTY p_fOutMax
```

</details>

<details>
<summary><strong>p_fOutMin</strong></summary>

```st
PROPERTY p_fOutMin
```

</details>

