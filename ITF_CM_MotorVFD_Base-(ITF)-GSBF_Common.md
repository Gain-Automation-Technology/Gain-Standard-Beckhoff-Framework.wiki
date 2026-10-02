[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorVFD/_DUTs/ITF_CM_MotorVFD_Base.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorVFD/_DUTs/ITF_CM_MotorVFD_Base.TcIO)


# ITF_CM_MotorVFD_Base (ITF)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_MotorVFD_Base {
        <<interface>>
        +p_fActSpeed : LREAL
        +p_fReqSpeed : LREAL
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_MotorVFD_Base:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_fActSpeed` | `LREAL` | Actual speed |
| `p_fReqSpeed` | `LREAL` | Set speed to drive |
