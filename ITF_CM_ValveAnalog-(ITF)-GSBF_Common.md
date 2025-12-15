
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_ValveAnalog (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_ValveAnalog/_DUTs/ITF_CM_ValveAnalog.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Valve/CM_ValveAnalog/_DUTs/ITF_CM_ValveAnalog.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_ValveAnalog {
        <<interface>>
        +p_itfAlarms : ITF_CM_ValveAnalog_Alarms
        +p_itfConfig : ITF_CM_ValveAnalog_Config
        +p_itfHardware : ITF_CM_ValveAnalog_Hardware
        +p_itfStatistics : ITF_CM_ValveAnalog_Statistics
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_ValveAnalog:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_itfAlarms` | [ITF_CM_ValveAnalog_Alarms](ITF_CM_ValveAnalog_Alarms-%28ITF%29-GSBF_Common) | Gets the interface to the alarms |
| `p_itfConfig` | [ITF_CM_ValveAnalog_Config](ITF_CM_ValveAnalog_Config-%28ITF%29-GSBF_Common) | Gets the interface to the configuration |
| `p_itfHardware` | [ITF_CM_ValveAnalog_Hardware](ITF_CM_ValveAnalog_Hardware-%28ITF%29-GSBF_Common) | Gets the interface to the hardware |
| `p_itfStatistics` | [ITF_CM_ValveAnalog_Statistics](ITF_CM_ValveAnalog_Statistics-%28ITF%29-GSBF_Common) | Gets the interface to the configuration |
