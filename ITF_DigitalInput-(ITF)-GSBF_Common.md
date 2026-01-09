
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_DigitalInput (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/DigitalInput/_DUTs/ITF_DigitalInput.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/IO/DigitalInput/_DUTs/ITF_DigitalInput.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)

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
    class ITF_DigitalInput:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_bStaValue` | `BOOL` | Filtered value input (can be inverted) |
| `p_bStaValueOsf` | `BOOL` | Filtered value input (can be inverted) one shot falling edge value input |
| `p_bStaValueOsr` | `BOOL` | Filtered value input (can be inverted) one shot rising edge value input |
| `p_bStaValueRaw` | `BOOL` | Unfiltered value input (can be inverted) |
| `p_bStaValueRawOsf` | `BOOL` | Unfiltered value input (can be inverted) one shot falling edge raw value input |
| `p_bStaValueRawOsr` | `BOOL` | Unfiltered value input (can be inverted) one shot rising edge raw value input |
| `p_itfConfig` | [ITF_DigitalInput_Config](ITF_DigitalInput_Config-%28ITF%29-GSBF_Common) | Gets the interface to the configuration |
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

