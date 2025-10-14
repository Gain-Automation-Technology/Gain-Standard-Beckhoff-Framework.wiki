# ITF_CM_MotorDol (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/_DUTs/ITF_CM_MotorDol.TcIO](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/_DUTs/ITF_CM_MotorDol.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_MotorDol {
        <<interface>>
        +p_bStaMovingFwd : BOOL
        +p_bStaMovingRev : BOOL
        +p_bStaReady : BOOL
        +p_bStaStandstill : BOOL
        +p_rstConfig : REFERENCE TO ST_CM_MotorDol_Config
        +p_rstStatistics : REFERENCE TO ST_CM_MotorDol_Statistics
        +m_StartFwd() BOOL
        +m_StartRev() BOOL
        +m_StatisticsReset() BOOL
        +m_Stop() BOOL
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_MotorDol interfaceClass
```

## Methods

<details>
<summary><strong>m_StartFwd</strong> → BOOL</summary>

Start moving the motor forward

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_StartRev</strong> → BOOL</summary>

Start moving the motor in reverse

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

Stop the motor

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
<summary><strong>p_bStaStandstill</strong></summary>

Get a BOOLEAN indicating whether the motor is in standstill or not

```st
PROPERTY p_bStaStandstill : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_rstConfig</strong></summary>

Get i_stConfig

```st
PROPERTY p_rstConfig : REFERENCE TO ST_CM_MotorDol_Config
```

**Access:** Read

</details>

<details>
<summary><strong>p_rstStatistics</strong></summary>

Get s_stStatistics

```st
PROPERTY p_rstStatistics : REFERENCE TO ST_CM_MotorDol_Statistics
```

**Access:** Read

</details>

