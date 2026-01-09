
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_Motor_Base_Statistics (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_Motor_Base/_Statistics/ITF_CM_Motor_Base_Statistics.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_Motor_Base/_Statistics/ITF_CM_Motor_Base_Statistics.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_Motor_Base_Statistics {
        <<interface>>
        +p_nCntStartFwd : ULINT
        +p_nCntStartRev : ULINT
        +p_tmRunTimeFwd : LTIME
        +p_tmRunTimeRev : LTIME
        +m_AddRunTimeFwd()
        +m_AddRunTimeRev()
        +m_IncStartFwd()
        +m_IncStartRev()
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_Motor_Base_Statistics:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_nCntStartFwd` | `ULINT` |  |
| `p_nCntStartRev` | `ULINT` |  |
| `p_tmRunTimeFwd` | `LTIME` |  |
| `p_tmRunTimeRev` | `LTIME` |  |
## Methods

<details>
<summary><strong>m_AddRunTimeFwd</strong></summary>

Auto-generated description for AddRunTimeFwd.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_tmTime` | `LTIME` | INPUT | Time |

</details>

<details>
<summary><strong>m_AddRunTimeRev</strong></summary>

Auto-generated description for AddRunTimeRev.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_tmTime` | `LTIME` | INPUT | Time |

</details>

<details>
<summary><strong>m_IncStartFwd</strong></summary>

Auto-generated description for IncStartFwd.

</details>

<details>
<summary><strong>m_IncStartRev</strong></summary>

Auto-generated description for IncStartRev.

</details>

