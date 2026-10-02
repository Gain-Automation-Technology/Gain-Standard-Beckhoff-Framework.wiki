[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/DigitalOutput/_DUTs/ITF_DigitalOutput.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/POUs/5_Auxiliary/IO/DigitalOutput/_DUTs/ITF_DigitalOutput.TcIO)


# ITF_DigitalOutput (ITF)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class ITF_DigitalOutput {
        <<interface>>
        +p_bValue : BOOL
        +p_itfConfig : ITF_DigitalOutput_Config
        +m_Force() BOOL
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_DigitalOutput:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_bValue` | `BOOL` | Requested value for output (can be inverted) |
| `p_itfConfig` | [ITF_DigitalOutput_Config](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) | Gets the interface to the configuration |
## Methods

<details>
<summary><strong>m_Force</strong> → BOOL</summary>

Method to turn the forcing on and set force value with i_bValue, overrules simulation mode.
Returns TRUE if forcing is turned ON.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bForce` | `BOOL` | INPUT | Set in force mode |
| `i_bValue` | `BOOL` | INPUT | force value |

#### Returns
**BOOL** - Method to turn the forcing on and set force value with i_bValue, overrules simulation mode.
Returns TRUE if forcing is turned ON.
</details>

