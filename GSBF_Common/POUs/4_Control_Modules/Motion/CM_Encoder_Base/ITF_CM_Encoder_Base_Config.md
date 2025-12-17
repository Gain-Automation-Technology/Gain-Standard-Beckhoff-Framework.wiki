
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_Encoder_Base_Config (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/_Config/ITF_CM_Encoder_Base_Config.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/_Config/ITF_CM_Encoder_Base_Config.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_Encoder_Base_Config {
        <<interface>>
        +p_bEnableCalibration : BOOL
        +p_eAxisType : E_CM_Encoder_AxisType
        +p_fSetReferencePos : LREAL
        +p_itfAlmAxis : ITF_AlarmHandler_Config
        +p_itfAlmServoCommand : ITF_AlarmHandler_Config
        +p_itfAlmWriteEncoderOffset : ITF_AlarmHandler_Config
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_Encoder_Base_Config:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_bEnableCalibration` | `BOOL` | Get/Set configuration |
| `p_eAxisType` | [E_CM_Encoder_AxisType](GSBF_Common/DUTs/E_CM_Encoder_AxisType) | Get/Set configuration |
| `p_fSetReferencePos` | `LREAL` | Get/Set configuration |
| `p_itfAlmAxis` | [ITF_AlarmHandler_Config](GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/_DUTs/ITF_AlarmHandler_Config) | Get/Set configuration |
| `p_itfAlmServoCommand` | [ITF_AlarmHandler_Config](GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/_DUTs/ITF_AlarmHandler_Config) | Get/Set configuration |
| `p_itfAlmWriteEncoderOffset` | [ITF_AlarmHandler_Config](GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/_DUTs/ITF_AlarmHandler_Config) | Get/Set configuration |
