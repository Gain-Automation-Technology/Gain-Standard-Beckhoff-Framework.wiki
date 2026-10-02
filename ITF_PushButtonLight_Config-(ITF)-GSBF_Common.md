[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/PushButtonLight/_Config/ITF_PushButtonLight_Config.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/POUs/5_Auxiliary/IO/PushButtonLight/_Config/ITF_PushButtonLight_Config.TcIO)


# ITF_PushButtonLight_Config (ITF)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_PushButtonLight_Config {
        <<interface>>
        +p_itfLight : ITF_Light_Config
        +p_itfPushButton : ITF_DigitalInput_Config
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_PushButtonLight_Config:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_itfLight` | [ITF_Light_Config](ITF_Light_Config-%28ITF%29-GSBF_Common) | Get/Set configuration |
| `p_itfPushButton` | [ITF_DigitalInput_Config](ITF_DigitalInput_Config-%28ITF%29-GSBF_Common) | Get/Set configuration |
