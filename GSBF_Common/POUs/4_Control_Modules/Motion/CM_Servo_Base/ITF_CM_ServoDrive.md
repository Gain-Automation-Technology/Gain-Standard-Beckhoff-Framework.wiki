
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_ServoDrive (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_Servo_Base/_DUTs/ITF_CM_ServoDrive.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_Servo_Base/_DUTs/ITF_CM_ServoDrive.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_ServoDrive {
        <<interface>>
        +p_bStaBrakeUnlocked : BOOL
        +p_fStaActTorque : LREAL
        +p_itfStaReferenceSensor : ITF_DigitalInput
        +p_nStaDriveErrorCode : UDINT
        +m_BrakeLock()
        +m_BrakeUnLock()
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_ServoDrive:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_bStaBrakeUnlocked` | `BOOL` | Get the status of the brake. TRUE = unlocked, FALSE = locked. |
| `p_fStaActTorque` | `LREAL` | Get fActualTorque |
| `p_itfStaReferenceSensor` | [ITF_DigitalInput](GSBF_Common/POUs/5_Auxiliary/IO/DigitalInput/_DUTs/ITF_DigitalInput) | Get the interface of the reference sensor. |
| `p_nStaDriveErrorCode` | `UDINT` | Get s_nDriveError |
## Methods

<details>
<summary><strong>m_BrakeLock</strong></summary>

Locks the brake of the servo.

</details>

<details>
<summary><strong>m_BrakeUnLock</strong></summary>

Unlocks the brake of the servo.

</details>

