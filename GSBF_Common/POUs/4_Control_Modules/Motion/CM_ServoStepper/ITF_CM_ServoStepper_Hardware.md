
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_ServoStepper_Hardware (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoStepper/_Hardware/ITF_CM_ServoStepper_Hardware.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoStepper/_Hardware/ITF_CM_ServoStepper_Hardware.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_ServoStepper_Hardware {
        <<interface>>
        +p_itfDtReference : ITF_DigitalInput
        +p_nDriveDiagCode : UDINT
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_ServoStepper_Hardware:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_itfDtReference` | [ITF_DigitalInput](GSBF_Common/POUs/5_Auxiliary/IO/DigitalInput/_DUTs/ITF_DigitalInput) | Get/Set hardware interface |
| `p_nDriveDiagCode` | `UDINT` | Get the drive diagnose from the hardware |
