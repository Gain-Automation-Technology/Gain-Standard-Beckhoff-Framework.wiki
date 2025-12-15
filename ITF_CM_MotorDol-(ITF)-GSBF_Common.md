
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_MotorDol (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/_DUTs/ITF_CM_MotorDol.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/_DUTs/ITF_CM_MotorDol.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_MotorDol {
        <<interface>>
        +p_itfAlarms : ITF_CM_MotorDol_Alarms
        +p_itfConfig : ITF_CM_MotorDol_Config
        +p_itfHardware : ITF_CM_MotorDol_Hardware
        +p_itfStatistics : ITF_CM_Motor_Base_Statistics
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_MotorDol:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_itfAlarms` | [ITF_CM_MotorDol_Alarms](ITF_CM_MotorDol_Alarms-%28ITF%29-GSBF_Common) | Gets the interface to the alarms |
| `p_itfConfig` | [ITF_CM_MotorDol_Config](ITF_CM_MotorDol_Config-%28ITF%29-GSBF_Common) | Gets the interface to the configuration |
| `p_itfHardware` | [ITF_CM_MotorDol_Hardware](ITF_CM_MotorDol_Hardware-%28ITF%29-GSBF_Common) | Gets the interface to the hardware |
| `p_itfStatistics` | [ITF_CM_Motor_Base_Statistics](ITF_CM_Motor_Base_Statistics-%28ITF%29-GSBF_Common) | Gets the interface to the Statistics |
