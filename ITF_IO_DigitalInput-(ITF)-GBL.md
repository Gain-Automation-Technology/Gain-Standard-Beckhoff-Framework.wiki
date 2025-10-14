# ITF_IO_DigitalInput (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/DigitalInput/_DUTs/ITF_IO_DigitalInput.TcIO](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/DigitalInput/_DUTs/ITF_IO_DigitalInput.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_IO_DigitalInput {
        <<interface>>
        +p_bStaValue : BOOL
        +p_bStaValueOsf : BOOL
        +p_bStaValueOsr : BOOL
        +p_bStaValueRaw : BOOL
        +p_bStaValueRawOsf : BOOL
        +p_bStaValueRawOsr : BOOL
        +p_rstConfig : REFERENCE TO ST_DigitalInput_Config
        +m_SimulationOff() BOOL
        +m_SimulationOn() BOOL
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_IO_DigitalInput interfaceClass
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
| `i_bValue` | `BOOL` | INPUT |  |

#### Returns
**BOOL**
</details>

## Properties

<details>
<summary><strong>p_bStaValue</strong></summary>

Filtered value input (can be inverted)

```st
PROPERTY p_bStaValue : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaValueOsf</strong></summary>

Filtered value input (can be inverted) one shot falling edge value input

```st
PROPERTY p_bStaValueOsf : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaValueOsr</strong></summary>

Filtered value input (can be inverted) one shot rising edge value input

```st
PROPERTY p_bStaValueOsr : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaValueRaw</strong></summary>

Unfiltered value input (can be inverted)

```st
PROPERTY p_bStaValueRaw : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaValueRawOsf</strong></summary>

Unfiltered value input (can be inverted) one shot falling edge raw value input

```st
PROPERTY p_bStaValueRawOsf : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaValueRawOsr</strong></summary>

Unfiltered value input (can be inverted) one shot rising edge raw value input

```st
PROPERTY p_bStaValueRawOsr : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_rstConfig</strong></summary>

Config Interface

```st
PROPERTY p_rstConfig : REFERENCE TO ST_DigitalInput_Config
```

**Access:** Read

</details>

