[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_ValveAnalog/_Statistics/ITF_CM_ValveAnalog_Statistics.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/POUs/4_Control_Modules/Valve/CM_ValveAnalog/_Statistics/ITF_CM_ValveAnalog_Statistics.TcIO)


# ITF_CM_ValveAnalog_Statistics (ITF)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)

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

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_tmMoving` | `TIME` |  |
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
| `i_tmTime` | `TIME` | INPUT | Time |

</details>

