
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_AnalogOutput (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/AnalogOutput/_DUTs/ITF_AnalogOutput.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/IO/AnalogOutput/_DUTs/ITF_AnalogOutput.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class ITF_AnalogOutput {
        <<interface>>
        +p_fStaValueRaw : LREAL
        +p_fValue : LREAL
        +p_itfConfig : ITF_AnalogOutput_Config
        +m_Force() BOOL
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_AnalogOutput:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_fStaValueRaw` | `LREAL` | Raw value of analogue output |
| `p_fValue` | `LREAL` | Output data value in engineering units |
| `p_itfConfig` | `ITF_AnalogOutput_Config` | Gets the interface to the configuration |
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

