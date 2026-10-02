[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_Servo_Base/_Config/ITF_CM_Servo_Base_Config.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/POUs/4_Control_Modules/Motion/CM_Servo_Base/_Config/ITF_CM_Servo_Base_Config.TcIO)


# ITF_CM_Servo_Base_Config (ITF)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_Servo_Base_Config {
        <<interface>>
        +p_bEnableManualForward : BOOL
        +p_bEnableManualReverse : BOOL
        +p_itfAlmNotReady : ITF_AlarmHandler_Config
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_Servo_Base_Config:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_bEnableManualForward` | `BOOL` | Get/Set configuration |
| `p_bEnableManualReverse` | `BOOL` | Get/Set configuration |
| `p_itfAlmNotReady` | [ITF_AlarmHandler_Config](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | Get/Set configuration |
