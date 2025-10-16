# FB_CM_MotorVFD_Base_Statistics (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Base/_DUTs/FB_CM_MotorVFD_Base_Statistics.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Base/_DUTs/FB_CM_MotorVFD_Base_Statistics.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_MotorVFD_Base_Statistics {
        +m_AddHmi(): BOOL
        +p_nCntStartFwd
        +p_nCntStartRev
        +p_nCntStop
    }

    class FB_CM_Base_Statistics {
    }

    FB_CM_MotorVFD_Base_Statistics --|> FB_CM_Base_Statistics : extends
```

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Base_Statistics](FB_CM_Base_Statistics-%28POU%29-GBL)
### Interfaces/Implements

- Implements: —


## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_nCntStartFwd` |`ULINT`| `` |  |
| `s_nCntStartRev` |`ULINT`| `` |  |
| `s_nCntStop` |`ULINT`| `` |  |


## Properties

<details>
<summary><strong>p_nCntStartFwd</strong></summary>

```st
PROPERTY p_nCntStartFwd : ULINT
```

</details>

<details>
<summary><strong>p_nCntStartRev</strong></summary>

```st
PROPERTY p_nCntStartRev : ULINT
```

</details>

<details>
<summary><strong>p_nCntStop</strong></summary>

```st
PROPERTY p_nCntStop : ULINT
```

</details>

