# ITF_IO_AnalogInput (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/AnalogInput/_DUTs/ITF_IO_AnalogInput.TcIO](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/AnalogInput/_DUTs/ITF_IO_AnalogInput.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_IO_AnalogInput {
        <<interface>>
        +p_bStaError : BOOL
        +p_bStaOverrange : BOOL
        +p_bStaUnderrange : BOOL
        +p_fStaValue : LREAL
        +p_fStaValueRaw : LREAL
        +p_rstConfig : REFERENCE TO ST_AnalogInput_Config
        +m_SimulationOff() BOOL
        +m_SimulationOn() BOOL
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_IO_AnalogInput interfaceClass
```

## Methods

<details>
<summary><strong>m_SimulationOff</strong> → BOOL</summary>

Simulation off

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_SimulationOn</strong> → BOOL</summary>

Simulation on

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_fValue` | `LREAL` | INPUT |  |

#### Returns
**BOOL**
</details>

## Properties

<details>
<summary><strong>p_bStaError</strong></summary>

Analogue input error status from hardware

```st
PROPERTY p_bStaError : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaOverrange</strong></summary>

Status overrange analogue input

```st
PROPERTY p_bStaOverrange : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaUnderrange</strong></summary>

Status underrange analogue input

```st
PROPERTY p_bStaUnderrange : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_fStaValue</strong></summary>

Scaled  value of analogue input in engineering units

```st
PROPERTY p_fStaValue : LREAL
```

**Access:** Read

</details>

<details>
<summary><strong>p_fStaValueRaw</strong></summary>

Raw value of analogue input

```st
PROPERTY p_fStaValueRaw : LREAL
```

**Access:** Read

</details>

<details>
<summary><strong>p_rstConfig</strong></summary>

Config Interface

```st
PROPERTY p_rstConfig : REFERENCE TO ST_AnalogInput_Config
```

**Access:** Read

</details>

