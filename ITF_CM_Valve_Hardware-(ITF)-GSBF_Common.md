[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve/_Hardware/ITF_CM_Valve_Hardware.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve/_Hardware/ITF_CM_Valve_Hardware.TcIO)


# ITF_CM_Valve_Hardware (ITF)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_Valve_Hardware {
        <<interface>>
        +p_ItfFbOff : ITF_DigitalInput
        +p_ItfFbOn : ITF_DigitalInput
        +p_itfVvOff : ITF_DigitalOutput
        +p_itfVvOn : ITF_DigitalOutput
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_Valve_Hardware:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_ItfFbOff` | [ITF_DigitalInput](ITF_DigitalInput-%28ITF%29-GSBF_Common) | Get/Set hardware interface |
| `p_ItfFbOn` | [ITF_DigitalInput](ITF_DigitalInput-%28ITF%29-GSBF_Common) | Get/Set hardware interface |
| `p_itfVvOff` | [ITF_DigitalOutput](ITF_DigitalOutput-%28ITF%29-GSBF_Common) | Get/Set hardware interface |
| `p_itfVvOn` | [ITF_DigitalOutput](ITF_DigitalOutput-%28ITF%29-GSBF_Common) | Get/Set hardware interface |
