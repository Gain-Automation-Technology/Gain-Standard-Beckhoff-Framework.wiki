
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_ServoDrive (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_Servo_Base/_DUTs/ITF_CM_ServoDrive.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_Servo_Base/_DUTs/ITF_CM_ServoDrive.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)
- [Properties](#properties)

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

## Methods

<details>
<summary><strong>m_BrakeLock</strong></summary>

Locks the brake of the servo.

</details>

<details>
<summary><strong>m_BrakeUnLock</strong></summary>

Unlocks the brake of the servo.

</details>

## Properties

<details>
<summary><strong>p_bStaBrakeUnlocked</strong> : BOOL</summary>

Get the status of the brake. TRUE = unlocked, FALSE = locked.

```st
PROPERTY p_bStaBrakeUnlocked : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_fStaActTorque</strong> : LREAL</summary>

Get fActualTorque

```st
PROPERTY p_fStaActTorque : LREAL
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfStaReferenceSensor</strong> : <a href="ITF_DigitalInput-%28ITF%29-GSBF_Common">ITF_DigitalInput</a></summary>

Get the interface of the reference sensor.

```st
PROPERTY p_itfStaReferenceSensor : ITF_DigitalInput
```

**Access:** Read

</details>

<details>
<summary><strong>p_nStaDriveErrorCode</strong> : UDINT</summary>

Get s_nDriveError

```st
PROPERTY p_nStaDriveErrorCode : UDINT
```

**Access:** Read

</details>

