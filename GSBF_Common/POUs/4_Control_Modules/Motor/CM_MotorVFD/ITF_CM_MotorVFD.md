
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_MotorVFD (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorVFD/_DUTs/ITF_CM_MotorVFD.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorVFD/_DUTs/ITF_CM_MotorVFD.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_MotorVFD {
        <<interface>>
        +p_fActCurrent : LREAL
        +p_fReqRampDown : LREAL
        +p_fReqRampUp : LREAL
        +p_itfAlarms : ITF_CM_MotorVFD_Alarms
        +p_itfConfig : ITF_CM_MotorVFD_Config
        +p_itfHardware : ITF_CM_MotorVFD_Hardware
        +p_itfStatistics : ITF_CM_Motor_Base_Statistics
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_MotorVFD:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_fActCurrent` | `LREAL` | Actual speed |
| `p_fReqRampDown` | `LREAL` | Ramp up time in seconds from minimum output value to maximum output value |
| `p_fReqRampUp` | `LREAL` | Ramp up time in seconds from minimum output value to maximum output value |
| `p_itfAlarms` | [ITF_CM_MotorVFD_Alarms](GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorVFD/_Alarms/ITF_CM_MotorVFD_Alarms) | Gets the interface to the alarms |
| `p_itfConfig` | [ITF_CM_MotorVFD_Config](GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorVFD/_Config/ITF_CM_MotorVFD_Config) | Gets the interface to the configuration |
| `p_itfHardware` | [ITF_CM_MotorVFD_Hardware](GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorVFD/_Hardware/ITF_CM_MotorVFD_Hardware) | Gets the interface to the hardware |
| `p_itfStatistics` | [ITF_CM_Motor_Base_Statistics](GSBF_Common/POUs/4_Control_Modules/Motor/CM_Motor_Base/_Statistics/ITF_CM_Motor_Base_Statistics) | Gets the interface to the Statistics |
