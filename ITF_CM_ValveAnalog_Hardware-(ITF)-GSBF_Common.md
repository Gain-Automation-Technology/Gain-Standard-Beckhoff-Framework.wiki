[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_ValveAnalog/_Hardware/ITF_CM_ValveAnalog_Hardware.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/POUs/4_Control_Modules/Valve/CM_ValveAnalog/_Hardware/ITF_CM_ValveAnalog_Hardware.TcIO)


# ITF_CM_ValveAnalog_Hardware (ITF)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_ValveAnalog_Hardware {
        <<interface>>
        +p_itfActPosition : ITF_AnalogInput
        +p_itfReqPosition : ITF_AnalogOutput
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_ValveAnalog_Hardware:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_itfActPosition` | [ITF_AnalogInput](ITF_AnalogInput-%28ITF%29-GSBF_Common) | Get/Set hardware interface |
| `p_itfReqPosition` | [ITF_AnalogOutput](ITF_AnalogOutput-%28ITF%29-GSBF_Common) | Get/Set hardware interface |
