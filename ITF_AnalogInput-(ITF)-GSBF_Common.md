
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_AnalogInput (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/AnalogInput/_DUTs/ITF_AnalogInput.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/IO/AnalogInput/_DUTs/ITF_AnalogInput.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_AnalogInput {
        <<interface>>
        +p_bStaError : BOOL
        +p_bStaOverrange : BOOL
        +p_bStaUnderrange : BOOL
        +p_fStaValue : LREAL
        +p_fStaValueRaw : LREAL
        +p_itfConfig : ITF_AnalogInput_Config
        +m_Force() BOOL
        +m_Simulation() BOOL
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_AnalogInput interfaceClass
```

## Methods

<details>
<summary><strong>m_Force</strong> → BOOL</summary>

Auto-generated description for Force (returns BOOL).

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bForce` | `BOOL` | INPUT | Set in force mode |
| `i_fValue` | `LREAL` | INPUT | force value |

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
| `i_fValue` | `LREAL` | INPUT | Simulation value |

#### Returns
**BOOL** - s BOOL).
</details>

## Properties

<details>
<summary><strong>p_bStaError</strong> : BOOL</summary>

Analogue input error status from hardware

```st
PROPERTY p_bStaError : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaOverrange</strong> : BOOL</summary>

Status overrange analogue input

```st
PROPERTY p_bStaOverrange : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaUnderrange</strong> : BOOL</summary>

Status underrange analogue input

```st
PROPERTY p_bStaUnderrange : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_fStaValue</strong> : LREAL</summary>

Scaled  value of analogue input in engineering units

```st
PROPERTY p_fStaValue : LREAL
```

**Access:** Read

</details>

<details>
<summary><strong>p_fStaValueRaw</strong> : LREAL</summary>

Raw value of analogue input

```st
PROPERTY p_fStaValueRaw : LREAL
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfConfig</strong> : <a href="ITF_AnalogInput_Config-%28ITF%29-GSBF_Common">ITF_AnalogInput_Config</a></summary>

Gets the interface to the configuration

```st
PROPERTY p_itfConfig : ITF_AnalogInput_Config
```

**Access:** Read

</details>

