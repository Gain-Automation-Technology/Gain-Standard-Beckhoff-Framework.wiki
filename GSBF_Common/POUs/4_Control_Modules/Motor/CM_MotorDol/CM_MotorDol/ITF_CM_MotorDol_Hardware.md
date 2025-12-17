
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_MotorDol_Hardware (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/_Hardware/ITF_CM_MotorDol_Hardware.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/_Hardware/ITF_CM_MotorDol_Hardware.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_MotorDol_Hardware {
        <<interface>>
        +p_itfFbForward : ITF_DigitalInput
        +p_itfFbReverse : ITF_DigitalInput
        +p_itfForward : ITF_DigitalOutput
        +p_itfReverse : ITF_DigitalOutput
        +p_itfStart : ITF_DigitalOutput
        +p_itfThThermOk : ITF_DigitalInput
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_MotorDol_Hardware:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_itfFbForward` | [ITF_DigitalInput](GSBF_Common/POUs/5_Auxiliary/IO/DigitalInput/_DUTs/ITF_DigitalInput) | Get/Set hardware interface |
| `p_itfFbReverse` | [ITF_DigitalInput](GSBF_Common/POUs/5_Auxiliary/IO/DigitalInput/_DUTs/ITF_DigitalInput) | Get/Set hardware interface |
| `p_itfForward` | [ITF_DigitalOutput](GSBF_Common/POUs/5_Auxiliary/IO/DigitalOutput/_DUTs/ITF_DigitalOutput) | Get/Set hardware interface |
| `p_itfReverse` | [ITF_DigitalOutput](GSBF_Common/POUs/5_Auxiliary/IO/DigitalOutput/_DUTs/ITF_DigitalOutput) | Get/Set hardware interface |
| `p_itfStart` | [ITF_DigitalOutput](GSBF_Common/POUs/5_Auxiliary/IO/DigitalOutput/_DUTs/ITF_DigitalOutput) | Get/Set hardware interface |
| `p_itfThThermOk` | [ITF_DigitalInput](GSBF_Common/POUs/5_Auxiliary/IO/DigitalInput/_DUTs/ITF_DigitalInput) | Get/Set hardware interface |
