[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoDrive/_Alarms/ITF_CM_ServoDrive_Alarms.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoDrive/_Alarms/ITF_CM_ServoDrive_Alarms.TcIO)


# ITF_CM_ServoDrive_Alarms (ITF)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_ServoDrive_Alarms {
        <<interface>>
        +p_itfAlmNotRef : ITF_AlarmHandler
        +p_itfAlmRefRunning : ITF_AlarmHandler
        +p_itfAlmRefToLong : ITF_AlarmHandler
        +p_itfAlmServoDrive : ITF_AlarmHandler
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_ServoDrive_Alarms:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_itfAlmNotRef` | [ITF_AlarmHandler](ITF_AlarmHandler-%28ITF%29-GSBF_Common) | Get/Set alarm interface |
| `p_itfAlmRefRunning` | [ITF_AlarmHandler](ITF_AlarmHandler-%28ITF%29-GSBF_Common) | Get/Set alarm interface |
| `p_itfAlmRefToLong` | [ITF_AlarmHandler](ITF_AlarmHandler-%28ITF%29-GSBF_Common) | Get/Set alarm interface |
| `p_itfAlmServoDrive` | [ITF_AlarmHandler](ITF_AlarmHandler-%28ITF%29-GSBF_Common) | Get/Set alarm interface |
