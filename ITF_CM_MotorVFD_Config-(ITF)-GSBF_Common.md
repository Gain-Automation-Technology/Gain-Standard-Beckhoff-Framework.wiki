
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_MotorVFD_Config (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorVFD/_Config/ITF_CM_MotorVFD_Config.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorVFD/_Config/ITF_CM_MotorVFD_Config.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_MotorVFD_Config {
        <<interface>>
        +p_bCfgEnableActSpeedFeedBack : BOOL
        +p_fCfgMaxSpeedDifference : LREAL
        +p_itfActCurrent : ITF_AnalogInput_Config
        +p_itfActSpeed : ITF_AnalogInput_Config
        +p_itfAlmDriveOverload : ITF_AlarmHandler_Config
        +p_itfAlmSpeed : ITF_AlarmHandler_Config
        +p_itfAlmThermal : ITF_AlarmHandler_Config
        +p_itfDirection : itf_DigitalOutput_Config
        +p_itfDriveOverload : ITF_DigitalInput_Config
        +p_itfReset : ITF_DigitalOutput_Config
        +p_itfRun : itf_DigitalOutput_Config
        +p_itfSetSpeed : ITF_AnalogOutput_config
        +p_itfThThermOk : itf_DigitalInput_Config
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_MotorVFD_Config:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_bCfgEnableActSpeedFeedBack` | `BOOL` | Get/Set configuration |
| `p_fCfgMaxSpeedDifference` | `LREAL` | Get/Set configuration |
| `p_itfActCurrent` | [ITF_AnalogInput_Config](ITF_AnalogInput_Config-%28ITF%29-GSBF_Common) | Get/Set configuration |
| `p_itfActSpeed` | [ITF_AnalogInput_Config](ITF_AnalogInput_Config-%28ITF%29-GSBF_Common) | Get/Set configuration |
| `p_itfAlmDriveOverload` | [ITF_AlarmHandler_Config](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | Get/Set configuration |
| `p_itfAlmSpeed` | [ITF_AlarmHandler_Config](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | Get/Set configuration |
| `p_itfAlmThermal` | [ITF_AlarmHandler_Config](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | Get/Set configuration |
| `p_itfDirection` | `itf_DigitalOutput_Config` | Get/Set configuration |
| `p_itfDriveOverload` | [ITF_DigitalInput_Config](ITF_DigitalInput_Config-%28ITF%29-GSBF_Common) | Get/Set configuration |
| `p_itfReset` | [ITF_DigitalOutput_Config](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) | Get/Set configuration |
| `p_itfRun` | `itf_DigitalOutput_Config` | Get/Set configuration |
| `p_itfSetSpeed` | [ITF_AnalogOutput_config](ITF_AnalogOutput_config-%28ITF%29-GSBF_Common) | Get/Set configuration |
| `p_itfThThermOk` | `itf_DigitalInput_Config` | Get/Set configuration |
