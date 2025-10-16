
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_CM_Valve_Statistics (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Valve/CM_Valve/_Statistics/FB_CM_Valve_Statistics.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Valve/CM_Valve/_Statistics/FB_CM_Valve_Statistics.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_Valve_Statistics {
        +m_Reset()
        +m_SetMoveOffTime()
        +m_SetMoveOnTime()
        +m_AddHmi(): BOOL
        +p_tmMoveOffTime
        +p_tmMoveOnTime
    }

    class FB_CM_Valve_Base_Statistics {
    }

    FB_CM_Valve_Statistics --|> FB_CM_Valve_Base_Statistics : extends

    class ITF_CM_Valve_Statistics {
        <<interface>>
    }

    FB_CM_Valve_Statistics ..|> ITF_CM_Valve_Statistics : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Valve_Base_Statistics](FB_CM_Valve_Base_Statistics-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_Valve_Statistics`


## Methods

<details>
<summary><strong>m_Reset</strong></summary>

Reset state

</details>

<details>
<summary><strong>m_SetMoveOffTime</strong></summary>

Set move off time

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_tmTime` | `TIME` | INPUT |  |

</details>

<details>
<summary><strong>m_SetMoveOnTime</strong></summary>

Set move on time

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_tmTime` | `TIME` | INPUT |  |

</details>

## Properties

<details>
<summary><strong>p_tmMoveOffTime</strong></summary>

```st
PROPERTY p_tmMoveOffTime : = &#39;call&#39;}
```

</details>

<details>
<summary><strong>p_tmMoveOnTime</strong></summary>

```st
PROPERTY p_tmMoveOnTime : = &#39;call&#39;}
```

</details>

