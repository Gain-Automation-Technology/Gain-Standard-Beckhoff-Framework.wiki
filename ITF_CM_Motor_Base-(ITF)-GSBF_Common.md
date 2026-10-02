[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_Motor_Base/_DUTs/ITF_CM_Motor_Base.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/POUs/4_Control_Modules/Motor/CM_Motor_Base/_DUTs/ITF_CM_Motor_Base.TcIO)


# ITF_CM_Motor_Base (ITF)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)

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

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_bStaReady` | `BOOL` | Get a BOOLEAN indicating whether the motor is ready or not |
| `p_bStaRunningFwd` | `BOOL` | Get a BOOLEAN indicating whether the motor is moving forward or not |
| `p_bStaRunningRev` | `BOOL` | Get a BOOLEAN indicating whether the motor is moving in reverse or not |
| `p_bStaStandstill` | `BOOL` | Get a BOOLEAN indicating whether the motor is in standstill or not |
## Methods

<details>
<summary><strong>m_StartFwd</strong> → BOOL</summary>

Start moving the motor forward.
Returns TRUE when motor is running forward

#### Returns
**BOOL** - Start moving the motor forward.
Returns TRUE when motor is running forward
</details>

<details>
<summary><strong>m_StartRev</strong> → BOOL</summary>

Start moving the motor in reverse
Returns TRUE if motor is running in reverse

#### Returns
**BOOL** - Start moving the motor in reverse
Returns TRUE if motor is running in reverse
</details>

<details>
<summary><strong>m_Stop</strong> → BOOL</summary>

Stop the motor. 
Returns TRUE if motor has stopped.

#### Returns
**BOOL** - Stop the motor. 
Returns TRUE if motor has stopped.
</details>

