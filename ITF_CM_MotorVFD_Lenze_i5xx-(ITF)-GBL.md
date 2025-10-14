# ITF_CM_MotorVFD_Lenze_i5xx (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD_Lenze_i5xx/_DUTs/ITF_CM_MotorVFD_Lenze_i5xx.TcIO](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD_Lenze_i5xx/_DUTs/ITF_CM_MotorVFD_Lenze_i5xx.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_MotorVFD_Lenze_i5xx {
        <<interface>>
        +p_bStaMovingFwd : BOOL
        +p_bStaMovingRev : BOOL
        +p_bStaReady : BOOL
        +p_bStaRunAtVelocity : BOOL
        +p_bStaStandstill : BOOL
        +p_fStaActVelo : LREAL //Actual speed of the motor
        +p_rstConfig : REFERENCE TO ST_CM_MotorVFD_Lenze_i5xx_Config
        +p_rstStatistics : REFERENCE TO ST_CM_MotorVFD_Lenze_i5xx_Statistics
        +m_Jog() BOOL
        +m_ReadParameters() BOOL
        +m_StartFwd() BOOL
        +m_StartRev() BOOL
        +m_StatisticsReset() BOOL
        +m_Stop() BOOL
        +m_WriteParameters() BOOL
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_MotorVFD_Lenze_i5xx interfaceClass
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
<summary><strong>m_ReadParameters</strong> → BOOL</summary>

Method to Retrieve all configured servicedata parameters from inverter.
items will be saved in rDrivePar

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_StartFwd</strong> → BOOL</summary>

Method to move the motor. Call once to start, use M_Halt to stop

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_fCfgVelocity` | `LREAL` | INPUT |  |

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_StartRev</strong> → BOOL</summary>

Method to, if allowed, reverse the motor. Call once to start, use M_Halt to stop

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_fCfgVelocity` | `LREAL` | INPUT |  |

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_StatisticsReset</strong> → BOOL</summary>

Statistics reset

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

<details>
<summary><strong>m_WriteParameters</strong> → BOOL</summary>

Method to Load all configured servicedata parameters to the inverter and give the command to store them.
items will be retrieved from stServiceData.astParameter[x].rLocalPar

#### Returns
**BOOL**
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
<summary><strong>p_bStaReady</strong></summary>

Get a BOOLEAN indicating whether the motor is ready or not

```st
PROPERTY p_bStaReady : BOOL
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
<summary><strong>p_fStaActVelo</strong></summary>

Property that returns LREAL with the actual speed of the motor

```st
PROPERTY p_fStaActVelo : LREAL //Actual speed of the motor
```

**Access:** Read

</details>

<details>
<summary><strong>p_rstConfig</strong></summary>

Property that returns reference to the motors configuration (ST_CM_MotorVFD_Lenze_i5xx_Config)

```st
PROPERTY p_rstConfig : REFERENCE TO ST_CM_MotorVFD_Lenze_i5xx_Config
```

**Access:** Read

</details>

<details>
<summary><strong>p_rstStatistics</strong></summary>

Get s_stStatistics

```st
PROPERTY p_rstStatistics : REFERENCE TO ST_CM_MotorVFD_Lenze_i5xx_Statistics
```

**Access:** Read

</details>

