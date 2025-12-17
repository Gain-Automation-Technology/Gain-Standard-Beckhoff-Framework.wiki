
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_ServoAX8000_Config (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoAX8000/_Config/ITF_CM_ServoAX8000_Config.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoAX8000/_Config/ITF_CM_ServoAX8000_Config.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_ServoAX8000_Config {
        <<interface>>
        +p_bEnableManualReference : BOOL
        +p_bMotorHasBrake : BOOL
        +p_bReqPosAfterReference : BOOL
        +p_eSetReferencetype : E_CM_Servo_ReferenceSwitchType
        +p_fReqPosAfterReference : LREAL
        +p_fSetMaxRefDistance : LREAL
        +p_fSetMaxTorque : LREAL
        +p_fSetReferenceTorque : LREAL
        +p_itfAlmNotRef : ITF_AlarmHandler_Config
        +p_itfAlmRefRunning : ITF_AlarmHandler_Config
        +p_itfAlmRefToLong : ITF_AlarmHandler_Config
        +p_itfAlmServoDrive : ITF_AlarmHandler_Config
        +p_itfDtReference : ITF_DigitalInput_Config
        +p_tmReferenceTimeOut : TIME
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_ServoAX8000_Config:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_bEnableManualReference` | `BOOL` | Get/Set configuration |
| `p_bMotorHasBrake` | `BOOL` | Get/Set configuration |
| `p_bReqPosAfterReference` | `BOOL` | Get/Set configuration |
| `p_eSetReferencetype` | [E_CM_Servo_ReferenceSwitchType](GSBF_Common/DUTs/E_CM_Servo_ReferenceSwitchType) | Get/Set configuration |
| `p_fReqPosAfterReference` | `LREAL` | Get/Set configuration |
| `p_fSetMaxRefDistance` | `LREAL` | Get/Set configuration |
| `p_fSetMaxTorque` | `LREAL` | Get/Set configuration |
| `p_fSetReferenceTorque` | `LREAL` | Get/Set configuration |
| `p_itfAlmNotRef` | [ITF_AlarmHandler_Config](GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/_DUTs/ITF_AlarmHandler_Config) | Get/Set configuration |
| `p_itfAlmRefRunning` | [ITF_AlarmHandler_Config](GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/_DUTs/ITF_AlarmHandler_Config) | Get/Set configuration |
| `p_itfAlmRefToLong` | [ITF_AlarmHandler_Config](GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/_DUTs/ITF_AlarmHandler_Config) | Get/Set configuration |
| `p_itfAlmServoDrive` | [ITF_AlarmHandler_Config](GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/_DUTs/ITF_AlarmHandler_Config) | Get/Set configuration |
| `p_itfDtReference` | [ITF_DigitalInput_Config](GSBF_Common/POUs/5_Auxiliary/IO/DigitalInput/_Config/ITF_DigitalInput_Config) | Get/Set configuration |
| `p_tmReferenceTimeOut` | `TIME` | Get/Set configuration |
