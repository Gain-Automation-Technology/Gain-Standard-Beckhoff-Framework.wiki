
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
| `p_itfActCurrent` | [ITF_AnalogInput](ITF_AnalogInput-%28ITF%29-GSBF_Common) |  |
| `p_itfActSpeed` | [ITF_AnalogInput](ITF_AnalogInput-%28ITF%29-GSBF_Common) |  |
| `p_itfDirection` | [ITF_DigitalOutput](ITF_DigitalOutput-%28ITF%29-GSBF_Common) | Get/Set hardware interface |
| `p_itfDriveOverload` | [ITF_DigitalInput](ITF_DigitalInput-%28ITF%29-GSBF_Common) |  |
| `p_itfReady` | [ITF_DigitalInput](ITF_DigitalInput-%28ITF%29-GSBF_Common) |  |
| `p_itfReset` | [ITF_DigitalOutput](ITF_DigitalOutput-%28ITF%29-GSBF_Common) |  |
| `p_itfRun` | [ITF_DigitalOutput](ITF_DigitalOutput-%28ITF%29-GSBF_Common) | Get/Set hardware interface |
| `p_itfSetSpeed` | [ITF_AnalogOutput](ITF_AnalogOutput-%28ITF%29-GSBF_Common) |  |
| `p_itfThThermOk` | [ITF_DigitalInput](ITF_DigitalInput-%28ITF%29-GSBF_Common) | Get/Set hardware interface |
