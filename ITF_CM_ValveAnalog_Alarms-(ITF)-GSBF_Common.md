[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_ValveAnalog/_Alarms/ITF_CM_ValveAnalog_Alarms.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/POUs/4_Control_Modules/Valve/CM_ValveAnalog/_Alarms/ITF_CM_ValveAnalog_Alarms.TcIO)


# ITF_CM_ValveAnalog_Alarms (ITF)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_ValveAnalog_Alarms {
        <<interface>>
        +p_itfAlmFeedbackPosition : ITF_AlarmHandler
        +p_itfAlmNotMoving : ITF_AlarmHandler
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_ValveAnalog_Alarms:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_itfAlmFeedbackPosition` | [ITF_AlarmHandler](ITF_AlarmHandler-%28ITF%29-GSBF_Common) | Get Alarm |
| `p_itfAlmNotMoving` | [ITF_AlarmHandler](ITF_AlarmHandler-%28ITF%29-GSBF_Common) | Get Alarm |
