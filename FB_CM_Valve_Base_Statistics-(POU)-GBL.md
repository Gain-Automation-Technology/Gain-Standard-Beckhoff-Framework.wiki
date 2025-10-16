# FB_CM_Valve_Base_Statistics (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Valve/CM_Valve_Base/_Statistics/FB_CM_Valve_Base_Statistics.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Valve/CM_Valve_Base/_Statistics/FB_CM_Valve_Base_Statistics.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_Valve_Base_Statistics {
        +m_IncOff()
        +m_IncOn()
        +m_IncRelease()
        +m_Reset()
        +m_AddHmi(): BOOL
        +p_nCntOff
        +p_nCntOn
        +p_nCntRelease
    }

    class FB_CM_Base_Statistics {
    }

    FB_CM_Valve_Base_Statistics --|> FB_CM_Base_Statistics : extends

    class ITF_CM_Valve_Base_Statistics {
        <<interface>>
    }

    FB_CM_Valve_Base_Statistics ..|> ITF_CM_Valve_Base_Statistics : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Base_Statistics](FB_CM_Base_Statistics-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_Valve_Base_Statistics`

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_nCntOn` |`ULINT`| `` |  |
| `s_nCntOff` |`ULINT`| `` |  |
| `s_nCntRelease` |`ULINT`| `` |  |


## Methods

<details>
<summary><strong>m_IncOff</strong></summary>

Inc off

</details>

<details>
<summary><strong>m_IncOn</strong></summary>

Inc on

</details>

<details>
<summary><strong>m_IncRelease</strong></summary>

Inc release

</details>

<details>
<summary><strong>m_Reset</strong></summary>

Reset state

</details>

## Properties

<details>
<summary><strong>p_nCntOff</strong></summary>

```st
PROPERTY p_nCntOff : = &#39;call&#39;}
```

</details>

<details>
<summary><strong>p_nCntOn</strong></summary>

```st
PROPERTY p_nCntOn : = &#39;call&#39;}
```

</details>

<details>
<summary><strong>p_nCntRelease</strong></summary>

```st
PROPERTY p_nCntRelease : = &#39;call&#39;}
```

</details>

