
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_ValveAnalog_Config (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_ValveAnalog/_Config/ITF_CM_ValveAnalog_Config.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Valve/CM_ValveAnalog/_Config/ITF_CM_ValveAnalog_Config.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_ValveAnalog_Config {
        <<interface>>
        +p_fInPosMargin : LREAL
        +p_fMaxPosition : LREAL
        +p_fMinPosition : LREAL
        +p_itfCfgaiActPosition : ITF_AnalogInput_Config
        +p_itfCfgAlmFeedbackPosition : ITF_AlarmHandler_Config
        +p_itfCfgAlmNotMoving : ITF_AlarmHandler_Config
        +p_itfCfgaoReqPosition : ITF_AnalogOutput_config
        +p_tmTotalMovingTime : TIME
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_ValveAnalog_Config:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_fInPosMargin` | `LREAL` | Get/Set configuration |
| `p_fMaxPosition` | `LREAL` | Get/Set configuration |
| `p_fMinPosition` | `LREAL` | Get/Set configuration |
| `p_itfCfgaiActPosition` | [ITF_AnalogInput_Config](GSBF_Common/POUs/5_Auxiliary/IO/AnalogInput/_Config/ITF_AnalogInput_Config) | Get/Set configuration |
| `p_itfCfgAlmFeedbackPosition` | [ITF_AlarmHandler_Config](GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/_DUTs/ITF_AlarmHandler_Config) | Get/Set configuration |
| `p_itfCfgAlmNotMoving` | [ITF_AlarmHandler_Config](GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/_DUTs/ITF_AlarmHandler_Config) | Get/Set configuration |
| `p_itfCfgaoReqPosition` | [ITF_AnalogOutput_config](GSBF_Common/POUs/5_Auxiliary/IO/AnalogOutput/_Config/ITF_AnalogOutput_config) | Get/Set configuration |
| `p_tmTotalMovingTime` | `TIME` | Get/Set configuration |
