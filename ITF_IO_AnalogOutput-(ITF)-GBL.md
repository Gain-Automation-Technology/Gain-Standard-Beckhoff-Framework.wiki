# ITF_IO_AnalogOutput (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/AnalogOutput/_DUTs/ITF_IO_AnalogOutput.TcIO](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/AnalogOutput/_DUTs/ITF_IO_AnalogOutput.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_IO_AnalogOutput {
        <<interface>>
        +p_fStaValue : LREAL
        +p_fStaValueRaw : LREAL
        +p_rstConfig : REFERENCE TO ST_AnalogOutput_Config
        +m_ForceOff() BOOL
        +m_ForceOn() BOOL
        +m_SimulationOff() BOOL
        +m_SimulationOn() BOOL
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_IO_AnalogOutput interfaceClass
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
| `i_fValue` | `LREAL` | INPUT |  |

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_SimulationOff</strong> → BOOL</summary>

Simulation off

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_SimulationOn</strong> → BOOL</summary>

Simulation on

#### Returns
**BOOL**
</details>

## Properties

<details>
<summary><strong>p_fStaValue</strong></summary>

Output data value in engineering units

```st
PROPERTY p_fStaValue : LREAL
```

**Access:** Read

</details>

<details>
<summary><strong>p_fStaValueRaw</strong></summary>

Raw value of analogue output

```st
PROPERTY p_fStaValueRaw : LREAL
```

**Access:** Read

</details>

<details>
<summary><strong>p_rstConfig</strong></summary>

Config Interface

```st
PROPERTY p_rstConfig : REFERENCE TO ST_AnalogOutput_Config
```

**Access:** Read

</details>

