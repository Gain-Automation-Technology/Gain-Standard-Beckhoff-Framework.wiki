
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_ServoDrive_Config (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoDrive/_Config/ITF_CM_ServoDrive_Config.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoDrive/_Config/ITF_CM_ServoDrive_Config.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_ServoDrive_Config {
        <<interface>>
        +p_bEnableManualReference : BOOL
        +p_bMotorHasBrake : BOOL
        +p_bReqPosAfterReference : BOOL
        +p_eSetReferencetype : E_CM_Servo_ReferenceSwitchType
        +p_fReqPosAfterReference : LREAL
        +p_fSetReferencePos : LREAL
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
    class ITF_CM_ServoDrive_Config:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_bEnableManualReference` | `BOOL` | Get/Set configuration |
| `p_bMotorHasBrake` | `BOOL` | Get/Set configuration |
| `p_bReqPosAfterReference` | `BOOL` | Get/Set configuration |
| `p_eSetReferencetype` | [E_CM_Servo_ReferenceSwitchType](E_CM_Servo_ReferenceSwitchType-%28DUT%29-GSBF_Common) | Get/Set configuration |
| `p_fReqPosAfterReference` | `LREAL` | Get/Set configuration |
| `p_fSetReferencePos` | `LREAL` | Get/Set configuration |
| `p_fSetMaxRefDistance` | `LREAL` | Get/Set configuration |
| `p_fSetMaxTorque` | `LREAL` | Get/Set configuration |
| `p_fSetReferenceTorque` | `LREAL` | Get/Set configuration |
| `p_itfAlmNotRef` | [ITF_AlarmHandler_Config](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | Get/Set configuration |
| `p_itfAlmRefRunning` | [ITF_AlarmHandler_Config](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | Get/Set configuration |
| `p_itfAlmRefToLong` | [ITF_AlarmHandler_Config](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | Get/Set configuration |
| `p_itfAlmServoDrive` | [ITF_AlarmHandler_Config](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | Get/Set configuration |
| `p_itfDtReference` | [ITF_DigitalInput_Config](ITF_DigitalInput_Config-%28ITF%29-GSBF_Common) | Get/Set configuration |
| `p_tmReferenceTimeOut` | `TIME` | Get/Set configuration |
