
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_ValveAnalog_Hardware (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_ValveAnalog/_Hardware/ITF_CM_ValveAnalog_Hardware.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Valve/CM_ValveAnalog/_Hardware/ITF_CM_ValveAnalog_Hardware.TcIO)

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
| `p_itfActPosition` | [ITF_AnalogInput](GSBF_Common/POUs/5_Auxiliary/IO/AnalogInput/_DUTs/ITF_AnalogInput) | Get/Set hardware interface |
| `p_itfReqPosition` | [ITF_AnalogOutput](GSBF_Common/POUs/5_Auxiliary/IO/AnalogOutput/_DUTs/ITF_AnalogOutput) | Get/Set hardware interface |
