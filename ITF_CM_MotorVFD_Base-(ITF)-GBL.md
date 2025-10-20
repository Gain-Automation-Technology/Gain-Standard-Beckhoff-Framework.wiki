
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# ITF_CM_MotorVFD_Base (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Base/_DUTs/ITF_CM_MotorVFD_Base.TcIO](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Base/_DUTs/ITF_CM_MotorVFD_Base.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_MotorVFD_Base {
        <<interface>>
        +p_bStaMovingFwd : BOOL
        +p_bStaMovingRev : BOOL
        +p_bStaRunAtVelocity : BOOL
        +p_bStaStandstill : BOOL
        +p_fStaActSpeed : LREAL //Actual speed of the motor
        +m_Jog() BOOL
        +m_StartFwd() BOOL
        +m_StartRev() BOOL
        +m_Stop() BOOL
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_MotorVFD_Base interfaceClass
```

## Methods

<details>
<summary><strong>m_Jog</strong> → BOOL</summary>

Method to jog the motor, should be actively called to keep jogging
stops immediately when no longer called

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdFast` | `BOOL` | INPUT |  |
| `i_bCmdReverse` | `BOOL` | INPUT |  |

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_StartFwd</strong> → BOOL</summary>

Method to move the motor. Call once to start, use M_Halt to stop

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_fCfgSpeed` | `LREAL` | INPUT |  |

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_StartRev</strong> → BOOL</summary>

Method to, if allowed, reverse the motor. Call once to start, use M_Halt to stop

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_fCfgSpeed` | `LREAL` | INPUT |  |

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_Stop</strong> → BOOL</summary>

Method to halt the motor, enables brake and returns true when velocity is zero

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCfgQuickStop` | `BOOL` | INPUT |  |

#### Returns
**BOOL** - s true when velocity is zero
</details>

## Properties

<details>
<summary><strong>p_bStaMovingFwd</strong></summary>

Get a BOOLEAN indicating whether the motor is moving forward or not

```st
PROPERTY p_bStaMovingFwd : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaMovingRev</strong></summary>

Get a BOOLEAN indicating whether the motor is moving in reverse or not

```st
PROPERTY p_bStaMovingRev : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaRunAtVelocity</strong></summary>

Property that returns BOOL whether the motor runs at commanded velocity

```st
PROPERTY p_bStaRunAtVelocity : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaStandstill</strong></summary>

Get a BOOLEAN indicating whether the motor is in standstill or not

```st
PROPERTY p_bStaStandstill : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_fStaActSpeed</strong></summary>

Property that returns LREAL with the actual speed of the motor

```st
PROPERTY p_fStaActSpeed : LREAL //Actual speed of the motor
```

**Access:** Read

</details>

