
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_Motor_Base_Statistics (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_Motor_Base/_Statistics/ITF_CM_Motor_Base_Statistics.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_Motor_Base/_Statistics/ITF_CM_Motor_Base_Statistics.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)
- [Properties](#properties)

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

## Methods

<details>
<summary><strong>m_AddRunTimeFwd</strong></summary>

Auto-generated description for AddRunTimeFwd.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_tmTime` | `LTIME` | INPUT |  |

</details>

<details>
<summary><strong>m_AddRunTimeRev</strong></summary>

Auto-generated description for AddRunTimeRev.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_tmTime` | `LTIME` | INPUT |  |

</details>

<details>
<summary><strong>m_IncStartFwd</strong></summary>

Auto-generated description for IncStartFwd.

</details>

<details>
<summary><strong>m_IncStartRev</strong></summary>

Auto-generated description for IncStartRev.

</details>

## Properties

<details>
<summary><strong>p_nCntStartFwd</strong> : ULINT</summary>

```st
PROPERTY p_nCntStartFwd : ULINT
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_nCntStartRev</strong> : ULINT</summary>

```st
PROPERTY p_nCntStartRev : ULINT
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_tmRunTimeFwd</strong> : LTIME</summary>

```st
PROPERTY p_tmRunTimeFwd : LTIME
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_tmRunTimeRev</strong> : LTIME</summary>

```st
PROPERTY p_tmRunTimeRev : LTIME
```

**Access:** Read/Write

</details>

