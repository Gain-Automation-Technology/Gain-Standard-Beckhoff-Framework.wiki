
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_ValveAnalog_Statistics (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_ValveAnalog/_Statistics/ITF_CM_ValveAnalog_Statistics.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Valve/CM_ValveAnalog/_Statistics/ITF_CM_ValveAnalog_Statistics.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_ValveAnalog_Statistics {
        <<interface>>
        +p_tmMoving : TIME
        +m_Reset()
        +m_SetMovingTime()
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_ValveAnalog_Statistics:::interfaceClass
```

## Methods

<details>
<summary><strong>m_Reset</strong></summary>

Auto-generated description for Reset.

</details>

<details>
<summary><strong>m_SetMovingTime</strong></summary>

Auto-generated description for SetMovingTime.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_tmTime` | `TIME` | INPUT |  |

</details>

## Properties

<details>
<summary><strong>p_tmMoving</strong> : TIME</summary>

```st
PROPERTY p_tmMoving : TIME
```

**Access:** Read/Write

</details>

