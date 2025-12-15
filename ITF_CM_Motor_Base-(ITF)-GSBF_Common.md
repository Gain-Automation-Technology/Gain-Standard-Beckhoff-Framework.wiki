
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_Motor_Base (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_Motor_Base/_DUTs/ITF_CM_Motor_Base.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_Motor_Base/_DUTs/ITF_CM_Motor_Base.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_Motor_Base {
        <<interface>>
        +p_bStaReady : BOOL
        +p_bStaRunningFwd : BOOL
        +p_bStaRunningRev : BOOL
        +p_bStaStandstill : BOOL
        +m_StartFwd() BOOL
        +m_StartRev() BOOL
        +m_Stop() BOOL
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_Motor_Base:::interfaceClass
```

## Methods

<details>
<summary><strong>m_StartFwd</strong> → BOOL</summary>

Auto-generated description for StartFwd (returns BOOL).

#### Returns
**BOOL** - s BOOL).
</details>

<details>
<summary><strong>m_StartRev</strong> → BOOL</summary>

Auto-generated description for StartRev (returns BOOL).

#### Returns
**BOOL** - s BOOL).
</details>

<details>
<summary><strong>m_Stop</strong> → BOOL</summary>

Auto-generated description for Stop (returns BOOL).

#### Returns
**BOOL** - s BOOL).
</details>

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_bStaReady` | `BOOL` | Get a BOOLEAN indicating whether the motor is ready or not |
| `p_bStaRunningFwd` | `BOOL` | Get a BOOLEAN indicating whether the motor is moving forward or not |
| `p_bStaRunningRev` | `BOOL` | Get a BOOLEAN indicating whether the motor is moving in reverse or not |
| `p_bStaStandstill` | `BOOL` | Get a BOOLEAN indicating whether the motor is in standstill or not |
