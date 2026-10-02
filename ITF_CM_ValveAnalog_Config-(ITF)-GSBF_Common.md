[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_ValveAnalog/_Config/ITF_CM_ValveAnalog_Config.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/POUs/4_Control_Modules/Valve/CM_ValveAnalog/_Config/ITF_CM_ValveAnalog_Config.TcIO)


# ITF_CM_ValveAnalog_Config (ITF)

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
| `p_itfCfgaiActPosition` | [ITF_AnalogInput_Config](ITF_AnalogInput_Config-%28ITF%29-GSBF_Common) | Get/Set configuration |
| `p_itfCfgAlmFeedbackPosition` | [ITF_AlarmHandler_Config](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | Get/Set configuration |
| `p_itfCfgAlmNotMoving` | [ITF_AlarmHandler_Config](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | Get/Set configuration |
| `p_itfCfgaoReqPosition` | [ITF_AnalogOutput_config](ITF_AnalogOutput_config-%28ITF%29-GSBF_Common) | Get/Set configuration |
| `p_tmTotalMovingTime` | `TIME` | Get/Set configuration |
