# ITF_CM_Valve (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Valve/CM_Valve/_DUTs/ITF_CM_Valve.TcIO](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Valve/CM_Valve/_DUTs/ITF_CM_Valve.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_Valve {
        <<interface>>
        +p_abStaFeedbackOff : ARRAY[1..Param_Machine.c_nCmValve_MaxNrOfFeedbacks] OF BOOL
        +p_abStaFeedbackOn : ARRAY[1..Param_Machine.c_nCmValve_MaxNrOfFeedbacks] OF BOOL
        +p_bStaPosOff : BOOL
        +p_bStaPosOn : BOOL
        +p_bStaPosReleased : BOOL
        +p_bStaPosUnknown : BOOL
        +p_rstConfig : REFERENCE TO ST_CM_Valve_Config
        +p_rstStatistics : REFERENCE TO ST_CM_Valve_Statistics
        +m_ForceOff() BOOL
        +m_ForceOn() BOOL
        +m_Off() BOOL
        +m_On() BOOL
        +m_Release() BOOL
        +m_StatisticsReset() BOOL
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_Valve interfaceClass
```

## Methods

<details>
<summary><strong>m_ForceOff</strong> → BOOL</summary>

Force off

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_ForceOn</strong> → BOOL</summary>

Force on

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bState` | `BOOL` | INPUT |  |

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_Off</strong> → BOOL</summary>

Off

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_On</strong> → BOOL</summary>

On

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_Release</strong> → BOOL</summary>

Release

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_StatisticsReset</strong> → BOOL</summary>

Statistics reset

#### Returns
**BOOL**
</details>

## Properties

<details>
<summary><strong>p_abStaFeedbackOff</strong></summary>

Get the feedback of the valve when OFF

```st
PROPERTY p_abStaFeedbackOff : ARRAY[1..Param_Machine.c_nCmValve_MaxNrOfFeedbacks] OF BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_abStaFeedbackOn</strong></summary>

Get the feedback of the valve when ON

```st
PROPERTY p_abStaFeedbackOn : ARRAY[1..Param_Machine.c_nCmValve_MaxNrOfFeedbacks] OF BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaPosOff</strong></summary>

Get the status of the valve when in OFF position. Returns TRUE when valve in OFF position, return FALSE when valve is not in OFF Position

```st
PROPERTY p_bStaPosOff : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaPosOn</strong></summary>

Get the status of the valve when in ON position. Returns TRUE when valve in ON position, return FALSE when valve is not in ON Position

```st
PROPERTY p_bStaPosOn : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaPosReleased</strong></summary>

Get the status of the valve when released. Returns TRUE when valve is released, return FALSE when valve is not released

```st
PROPERTY p_bStaPosReleased : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaPosUnknown</strong></summary>

Get the status of the valve when position is unknown. Returns TRUE when valve position is unkwown, return FALSE when valve position is not unkwown

```st
PROPERTY p_bStaPosUnknown : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_rstConfig</strong></summary>

Get i_stConfig

```st
PROPERTY p_rstConfig : REFERENCE TO ST_CM_Valve_Config
```

**Access:** Read

</details>

<details>
<summary><strong>p_rstStatistics</strong></summary>

Get s_stStatistics

```st
PROPERTY p_rstStatistics : REFERENCE TO ST_CM_Valve_Statistics
```

**Access:** Read

</details>

