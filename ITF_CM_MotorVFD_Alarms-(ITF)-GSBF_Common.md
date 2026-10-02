[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorVFD/_Alarms/ITF_CM_MotorVFD_Alarms.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorVFD/_Alarms/ITF_CM_MotorVFD_Alarms.TcIO)


# ITF_CM_MotorVFD_Alarms (ITF)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_MotorVFD_Alarms {
        <<interface>>
        +p_itfAlmDriveOverload : ITF_AlarmHandler
        +p_itfAlmSpeed : ITF_AlarmHandler
        +p_itfAlmThermal : ITF_AlarmHandler
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_MotorVFD_Alarms:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_itfAlmDriveOverload` | [ITF_AlarmHandler](ITF_AlarmHandler-%28ITF%29-GSBF_Common) | Get/Set alarm interface |
| `p_itfAlmSpeed` | [ITF_AlarmHandler](ITF_AlarmHandler-%28ITF%29-GSBF_Common) | Get/Set alarm interface |
| `p_itfAlmThermal` | [ITF_AlarmHandler](ITF_AlarmHandler-%28ITF%29-GSBF_Common) | Get/Set alarm interface |
