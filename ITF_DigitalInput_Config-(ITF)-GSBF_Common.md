[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/DigitalInput/_Config/ITF_DigitalInput_Config.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/POUs/5_Auxiliary/IO/DigitalInput/_Config/ITF_DigitalInput_Config.TcIO)


# ITF_DigitalInput_Config (ITF)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_DigitalInput_Config {
        <<interface>>
        +p_bCfgInvert : Bool
        +p_tmOffDelay : Time
        +p_tmOnDelay : Time
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_DigitalInput_Config:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_bCfgInvert` | `Bool` | Get/Set configuration |
| `p_tmOffDelay` | `Time` | Get/Set configuration |
| `p_tmOnDelay` | `Time` | Get/Set configuration |
