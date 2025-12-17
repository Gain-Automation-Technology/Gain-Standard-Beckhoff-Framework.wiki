
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_Valve_Config (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve/_Config/ITF_CM_Valve_Config.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve/_Config/ITF_CM_Valve_Config.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_Valve_Config {
        <<interface>>
        +p_itfCfgAlmFeedbackBothOn : ITF_AlarmHandler_Config
        +p_itfCfgAlmFeedbackOff : ITF_AlarmHandler_Config
        +p_itfCfgAlmFeedbackOn : ITF_AlarmHandler_Config
        +p_ItfFeedbackOff : ITF_DigitalInput_Config
        +p_ItfFeedbackOn : ITF_DigitalInput_Config
        +p_itfVvOff : ITF_DigitalOutput_Config
        +p_itfVvOn : ITF_DigitalOutput_Config
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_Valve_Config:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_itfCfgAlmFeedbackBothOn` | [ITF_AlarmHandler_Config](GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/_DUTs/ITF_AlarmHandler_Config) | Get/Set configuration |
| `p_itfCfgAlmFeedbackOff` | [ITF_AlarmHandler_Config](GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/_DUTs/ITF_AlarmHandler_Config) | Get/Set configuration |
| `p_itfCfgAlmFeedbackOn` | [ITF_AlarmHandler_Config](GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/_DUTs/ITF_AlarmHandler_Config) | Get/Set configuration |
| `p_ItfFeedbackOff` | [ITF_DigitalInput_Config](GSBF_Common/POUs/5_Auxiliary/IO/DigitalInput/_Config/ITF_DigitalInput_Config) | Get/Set configuration |
| `p_ItfFeedbackOn` | [ITF_DigitalInput_Config](GSBF_Common/POUs/5_Auxiliary/IO/DigitalInput/_Config/ITF_DigitalInput_Config) | Get/Set configuration |
| `p_itfVvOff` | [ITF_DigitalOutput_Config](GSBF_Common/POUs/5_Auxiliary/IO/DigitalOutput/_Config/ITF_DigitalOutput_Config) | Get/Set configuration |
| `p_itfVvOn` | [ITF_DigitalOutput_Config](GSBF_Common/POUs/5_Auxiliary/IO/DigitalOutput/_Config/ITF_DigitalOutput_Config) | Get/Set configuration |
