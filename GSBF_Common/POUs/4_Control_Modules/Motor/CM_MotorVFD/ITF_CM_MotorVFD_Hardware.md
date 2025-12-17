
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_MotorVFD_Hardware (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorVFD/_Hardware/ITF_CM_MotorVFD_Hardware.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorVFD/_Hardware/ITF_CM_MotorVFD_Hardware.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_MotorVFD_Hardware {
        <<interface>>
        +p_itfActCurrent : ITF_AnalogInput
        +p_itfActSpeed : ITF_AnalogInput
        +p_itfDirection : ITF_DigitalOutput
        +p_itfDriveOverload : ITF_DigitalInput
        +p_itfReady : ITF_DigitalInput
        +p_itfReset : ITF_DigitalOutput
        +p_itfRun : ITF_DigitalOutput
        +p_itfSetSpeed : ITF_AnalogOutput
        +p_itfThThermOk : ITF_DigitalInput
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_MotorVFD_Hardware:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_itfActCurrent` | [ITF_AnalogInput](GSBF_Common/POUs/5_Auxiliary/IO/AnalogInput/_DUTs/ITF_AnalogInput) |  |
| `p_itfActSpeed` | [ITF_AnalogInput](GSBF_Common/POUs/5_Auxiliary/IO/AnalogInput/_DUTs/ITF_AnalogInput) |  |
| `p_itfDirection` | [ITF_DigitalOutput](GSBF_Common/POUs/5_Auxiliary/IO/DigitalOutput/_DUTs/ITF_DigitalOutput) | Get/Set hardware interface |
| `p_itfDriveOverload` | [ITF_DigitalInput](GSBF_Common/POUs/5_Auxiliary/IO/DigitalInput/_DUTs/ITF_DigitalInput) |  |
| `p_itfReady` | [ITF_DigitalInput](GSBF_Common/POUs/5_Auxiliary/IO/DigitalInput/_DUTs/ITF_DigitalInput) |  |
| `p_itfReset` | [ITF_DigitalOutput](GSBF_Common/POUs/5_Auxiliary/IO/DigitalOutput/_DUTs/ITF_DigitalOutput) |  |
| `p_itfRun` | [ITF_DigitalOutput](GSBF_Common/POUs/5_Auxiliary/IO/DigitalOutput/_DUTs/ITF_DigitalOutput) | Get/Set hardware interface |
| `p_itfSetSpeed` | [ITF_AnalogOutput](GSBF_Common/POUs/5_Auxiliary/IO/AnalogOutput/_DUTs/ITF_AnalogOutput) |  |
| `p_itfThThermOk` | [ITF_DigitalInput](GSBF_Common/POUs/5_Auxiliary/IO/DigitalInput/_DUTs/ITF_DigitalInput) | Get/Set hardware interface |
