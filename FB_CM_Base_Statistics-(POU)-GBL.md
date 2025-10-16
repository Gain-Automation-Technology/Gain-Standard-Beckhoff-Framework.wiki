# FB_CM_Base_Statistics (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Base/_Statistics/FB_CM_Base_Statistics.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Base/_Statistics/FB_CM_Base_Statistics.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_Base_Statistics {
        +m_IncCntFaults()
        +m_Reset()
        +m_AddHmi(): BOOL
        +p_nCntFaults
    }

    class FB_BaseExt_Statistics {
    }

    FB_CM_Base_Statistics --|> FB_BaseExt_Statistics : extends

    class ITF_CM_Base_Statistics {
        <<interface>>
    }

    FB_CM_Base_Statistics ..|> ITF_CM_Base_Statistics : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt_Statistics](FB_BaseExt_Statistics-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_Base_Statistics`

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_nCntFaults` |`ULINT`| `` |  |


## Methods

<details>
<summary><strong>m_IncCntFaults</strong></summary>

Inc cnt faults

</details>

<details>
<summary><strong>m_Reset</strong></summary>

Reset state

</details>

## Properties

<details>
<summary><strong>p_nCntFaults</strong></summary>

```st
PROPERTY p_nCntFaults
```

</details>

