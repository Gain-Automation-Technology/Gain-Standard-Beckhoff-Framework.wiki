
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_DigitalInput (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/DigitalInput/_DUTs/ITF_DigitalInput.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/IO/DigitalInput/_DUTs/ITF_DigitalInput.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_DigitalInput {
        <<interface>>
        +p_bStaValue : BOOL
        +p_bStaValueOsf : BOOL
        +p_bStaValueOsr : BOOL
        +p_bStaValueRaw : BOOL
        +p_bStaValueRawOsf : BOOL
        +p_bStaValueRawOsr : BOOL
        +p_itfConfig : ITF_DigitalInput_Config
        +m_Force() BOOL
        +m_Simulation() BOOL
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_DigitalInput interfaceClass
```

## Methods

<details>
<summary><strong>m_Force</strong> → BOOL</summary>

Auto-generated description for Force (returns BOOL).

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bForce` | `BOOL` | INPUT | Set in force mode |
| `i_bValue` | `BOOL` | INPUT | force value |

#### Returns
**BOOL** - s BOOL).
</details>

<details>
<summary><strong>m_Simulation</strong> → BOOL</summary>

Auto-generated description for Simulation (returns BOOL).

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bSimulate` | `BOOL` | INPUT | Set in simulation mode |
| `i_bValue` | `BOOL` | INPUT | Simulation value |

#### Returns
**BOOL** - s BOOL).
</details>

## Properties

<details>
<summary><strong>p_bStaValue</strong> : BOOL</summary>

Filtered value input (can be inverted)

```st
PROPERTY p_bStaValue : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaValueOsf</strong> : BOOL</summary>

Filtered value input (can be inverted) one shot falling edge value input

```st
PROPERTY p_bStaValueOsf : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaValueOsr</strong> : BOOL</summary>

Filtered value input (can be inverted) one shot rising edge value input

```st
PROPERTY p_bStaValueOsr : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaValueRaw</strong> : BOOL</summary>

Unfiltered value input (can be inverted)

```st
PROPERTY p_bStaValueRaw : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaValueRawOsf</strong> : BOOL</summary>

Unfiltered value input (can be inverted) one shot falling edge raw value input

```st
PROPERTY p_bStaValueRawOsf : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaValueRawOsr</strong> : BOOL</summary>

Unfiltered value input (can be inverted) one shot rising edge raw value input

```st
PROPERTY p_bStaValueRawOsr : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfConfig</strong> : <a href="ITF_DigitalInput_Config-%28ITF%29-GSBF_Common">ITF_DigitalInput_Config</a></summary>

Gets the interface to the configuration

```st
PROPERTY p_itfConfig : ITF_DigitalInput_Config
```

**Access:** Read

</details>

