
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_Valve_Statistics (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve/_Statistics/ITF_CM_Valve_Statistics.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve/_Statistics/ITF_CM_Valve_Statistics.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_Valve_Statistics {
        <<interface>>
        +p_tmMoveOffTime : TIME
        +p_tmMoveOnTime : TIME
        +m_Reset()
        +m_SetMoveOffTime()
        +m_SetMoveOnTime()
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_Valve_Statistics:::interfaceClass
```

## Methods

<details>
<summary><strong>m_Reset</strong></summary>

Auto-generated description for Reset.

</details>

<details>
<summary><strong>m_SetMoveOffTime</strong></summary>

Auto-generated description for SetMoveOffTime.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_tmTime` | `TIME` | INPUT |  |

</details>

<details>
<summary><strong>m_SetMoveOnTime</strong></summary>

Auto-generated description for SetMoveOnTime.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_tmTime` | `TIME` | INPUT |  |

</details>

## Properties

<details>
<summary><strong>p_tmMoveOffTime</strong> : TIME</summary>

```st
PROPERTY p_tmMoveOffTime : TIME
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_tmMoveOnTime</strong> : TIME</summary>

```st
PROPERTY p_tmMoveOnTime : TIME
```

**Access:** Read/Write

</details>

