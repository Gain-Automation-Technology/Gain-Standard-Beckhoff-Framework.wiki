[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/AnalogInput/_DUTs/ITF_AnalogInput.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/POUs/5_Auxiliary/IO/AnalogInput/_DUTs/ITF_AnalogInput.TcIO)


# ITF_AnalogInput (ITF)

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
        +m_Force() BOOL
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
| `p_itfConfig` | [ITF_AnalogInput_Config](ITF_AnalogInput_Config-%28ITF%29-GSBF_Common) | Gets the interface to the configuration |
## Methods

<details>
<summary><strong>m_Force</strong> → BOOL</summary>

Method to turn the forcing on and set force value with i_bValue, overrules simulation mode.
Returns TRUE if forcing is turned ON.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bForce` | `BOOL` | INPUT | Set in force mode |
| `i_fValue` | `LREAL` | INPUT | force value |

#### Returns
**BOOL** - Method to turn the forcing on and set force value with i_bValue, overrules simulation mode.
Returns TRUE if forcing is turned ON.
</details>

<details>
<summary><strong>m_Simulation</strong> → BOOL</summary>

Method to turn the simulation on and set simulation value with i_fValue.
Returns TRUE if simulation is turned ON.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bSimulate` | `BOOL` | INPUT | Set in simulation mode |
| `i_fValue` | `LREAL` | INPUT | Simulation value |

#### Returns
**BOOL** - Method to turn the simulation on and set simulation value with i_fValue.
Returns TRUE if simulation is turned ON.
</details>

