[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/Light/_Config/ITF_Light_Config.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/POUs/5_Auxiliary/IO/Light/_Config/ITF_Light_Config.TcIO)


# ITF_Light_Config (ITF)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_Light_Config {
        <<interface>>
        +p_itfLight : ITF_DigitalOutput_Config
        +p_tmCfgFlashTimeOff : Time
        +p_tmCfgFlashTimeOn : Time
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_Light_Config:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_itfLight` | [ITF_DigitalOutput_Config](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) | Get/Set configuration |
| `p_tmCfgFlashTimeOff` | `Time` | Get/Set configuration |
| `p_tmCfgFlashTimeOn` | `Time` | Get/Set configuration |
