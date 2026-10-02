[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol_AnalogPositionFeedback/_DUTs/ITF_CM_MotorDol_AF.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol_AnalogPositionFeedback/_DUTs/ITF_CM_MotorDol_AF.TcIO)


# ITF_CM_MotorDol_AF (ITF)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_MotorDol_AF {
        <<interface>>
        +p_bStaInPosition : BOOL
        +p_fStaPosition : LREAL
        +p_rstConfigAF : REFERENCE TO ST_CM_MotorDol_AF_Config
        +m_MoveToPosition() BOOL
        +m_SetPosition() BOOL
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_MotorDol_AF:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_bStaInPosition` | `BOOL` | Property that returns BOOLEAN whether the motor is in position or not |
| `p_fStaPosition` | `LREAL` | Property that returns LREAL with the position of the motor |
| `p_rstConfigAF` | [REFERENCE TO ST_CM_MotorDol_AF_Config](ST_CM_MotorDol_AF_Config-%28DUT%29-GSBF_Common) | Property that returns reference to the motors configuration (ST_CM_MotorDol_AF_Config) |
## Methods

<details>
<summary><strong>m_MoveToPosition</strong> → BOOL</summary>

Move the motor to a specific position

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_fPosition` | `LREAL` | INPUT | New end position |

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_SetPosition</strong> → BOOL</summary>

Set the actual position of the motor.
Formula: fOffset = Actual hardware position - i_fActPosition 
Returns TRUE if offset is written to the configuration struct.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_fActPosition` | `LREAL` | INPUT | Wanted actual position |

#### Returns
**BOOL** - Set the actual position of the motor.
Formula: fOffset = Actual hardware position - i_fActPosition 
Returns TRUE if offset is written to the configuration struct.
</details>

