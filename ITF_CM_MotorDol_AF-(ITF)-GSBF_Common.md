
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_MotorDol_AF (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol_AnalogPositionFeedback/_DUTs/ITF_CM_MotorDol_AF.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol_AnalogPositionFeedback/_DUTs/ITF_CM_MotorDol_AF.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)
- [Properties](#properties)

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

## Methods

<details>
<summary><strong>m_MoveToPosition</strong> → BOOL</summary>

Move the motor to a specific position

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_fPosition` | `LREAL` | INPUT |  |

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_SetPosition</strong> → BOOL</summary>

Auto-generated description for SetPosition (returns BOOL).

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_fActPosition` | `LREAL` | INPUT | Wanted actual position |

#### Returns
**BOOL** - s BOOL).
</details>

## Properties

<details>
<summary><strong>p_bStaInPosition</strong> : BOOL</summary>

Property that returns BOOLEAN whether the motor is in position or not

```st
PROPERTY p_bStaInPosition : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_fStaPosition</strong> : LREAL</summary>

Property that returns LREAL with the position of the motor

```st
PROPERTY p_fStaPosition : LREAL
```

**Access:** Read

</details>

<details>
<summary><strong>p_rstConfigAF</strong> : <a href="ST_CM_MotorDol_AF_Config-%28DUT%29-GSBF_Common">REFERENCE TO ST_CM_MotorDol_AF_Config</a></summary>

Property that returns reference to the motors configuration (ST_CM_MotorDol_AF_Config)

```st
PROPERTY p_rstConfigAF : REFERENCE TO ST_CM_MotorDol_AF_Config
```

**Access:** Read

</details>

