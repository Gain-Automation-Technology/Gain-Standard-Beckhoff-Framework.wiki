# FB_CM_MotorDol_Base_Statistics (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol_Base/_Statistics/FB_CM_MotorDol_Base_Statistics.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol_Base/_Statistics/FB_CM_MotorDol_Base_Statistics.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_MotorDol_Base_Statistics {
        +m_AddRunTimeFwd()
        +m_AddRunTimeRev()
        +m_IncStartFwd()
        +m_IncStartRev()
        +m_Reset()
        +m_AddHmi(): BOOL
        +p_nCntStartFwd
        +p_nCntStartRev
        +p_tmRunTimeFwd
    }

    class FB_CM_Base_Statistics {
    }

    FB_CM_MotorDol_Base_Statistics --|> FB_CM_Base_Statistics : extends

    class ITF_CM_MotorDol_Base_Statistics {
        <<interface>>
    }

    FB_CM_MotorDol_Base_Statistics ..|> ITF_CM_MotorDol_Base_Statistics : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Base_Statistics](FB_CM_Base_Statistics-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_MotorDol_Base_Statistics`

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_nCntStartFwd` |`ULINT`| `` |  |
| `s_nCntStartRev` |`ULINT`| `` |  |
| `s_tmRunTimeFwd` |`LTIME`| `` |  |
| `s_tmRunTimeRev` |`LTIME`| `` |  |


## Methods

<details>
<summary><strong>m_AddRunTimeFwd</strong></summary>

Add run time fwd

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_tmTime` | `LTIME` | INPUT |  |

</details>

<details>
<summary><strong>m_AddRunTimeRev</strong></summary>

Add run time rev

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_tmTime` | `LTIME` | INPUT |  |

</details>

<details>
<summary><strong>m_IncStartFwd</strong></summary>

Inc start fwd

</details>

<details>
<summary><strong>m_IncStartRev</strong></summary>

Inc start rev

</details>

<details>
<summary><strong>m_Reset</strong></summary>

Reset state

</details>

## Properties

<details>
<summary><strong>p_nCntStartFwd</strong></summary>

```st
PROPERTY p_nCntStartFwd : = &#39;call&#39;}
```

</details>

<details>
<summary><strong>p_nCntStartRev</strong></summary>

```st
PROPERTY p_nCntStartRev : = &#39;call&#39;}
```

</details>

<details>
<summary><strong>p_tmRunTimeFwd</strong></summary>

```st
PROPERTY p_tmRunTimeFwd : = &#39;call&#39;}
```

</details>

<details>
<summary><strong>p_tmRunTimeRev</strong></summary>

```st
PROPERTY p_tmRunTimeRev : = &#39;call&#39;}
```

</details>

