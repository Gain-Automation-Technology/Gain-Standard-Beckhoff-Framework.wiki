
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_ServoVirtual (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_Servo_Virtual/_DUTs/ITF_CM_ServoVirtual.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_Servo_Virtual/_DUTs/ITF_CM_ServoVirtual.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_ServoVirtual {
        <<interface>>
        +p_itfConfig : ITF_CM_ServoVirtual_Config
        +p_itfStatistics : ITF_CM_Base_Statistics
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_ServoVirtual:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_itfConfig` | [ITF_CM_ServoVirtual_Config](GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoVirtual/_Config/ITF_CM_ServoVirtual_Config) | Gets the interface to the configuration |
| `p_itfStatistics` | [ITF_CM_Base_Statistics](GSBF_Common/POUs/4_Control_Modules/Base/_Statistics/ITF_CM_Base_Statistics) | Gets the interface to the Statistics |
