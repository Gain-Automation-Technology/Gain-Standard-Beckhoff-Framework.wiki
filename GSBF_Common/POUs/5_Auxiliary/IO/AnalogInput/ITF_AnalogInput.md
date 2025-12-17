
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_AnalogInput (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/AnalogInput/_DUTs/ITF_AnalogInput.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/IO/AnalogInput/_DUTs/ITF_AnalogInput.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)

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
        +m_Simulation() BOOL
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_AnalogInput:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_bStaError` | `BOOL` | Analogue input error status from hardware |
| `p_bStaOverrange` | `BOOL` | Status overrange analogue input |
| `p_bStaUnderrange` | `BOOL` | Status underrange analogue input |
| `p_fStaValue` | `LREAL` | Scaled  value of analogue input in engineering units |
| `p_fStaValueRaw` | `LREAL` | Raw value of analogue input |
| `p_itfConfig` | [ITF_AnalogInput_Config](GSBF_Common/POUs/5_Auxiliary/IO/AnalogInput/_Config/ITF_AnalogInput_Config) | Gets the interface to the configuration |
## Methods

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

