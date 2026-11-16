
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_Valve_Statistics (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve/_Statistics/ITF_CM_Valve_Statistics.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve/_Statistics/ITF_CM_Valve_Statistics.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)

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

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_tmMoveOffTime` | `TIME` |  |
| `p_tmMoveOnTime` | `TIME` |  |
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
| `i_tmTime` | `TIME` | INPUT | Time |

</details>

<details>
<summary><strong>m_SetMoveOnTime</strong></summary>

Auto-generated description for SetMoveOnTime.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_tmTime` | `TIME` | INPUT | Time |

</details>

