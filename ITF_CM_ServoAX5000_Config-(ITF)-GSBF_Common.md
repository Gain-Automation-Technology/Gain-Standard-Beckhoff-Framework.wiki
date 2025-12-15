
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_ServoAX5000_Config (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoAX5000/_Config/ITF_CM_ServoAX5000_Config.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoAX5000/_Config/ITF_CM_ServoAX5000_Config.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_ServoAX5000_Config {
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
    class ITF_CM_ServoAX5000_Config:::interfaceClass
```

## Properties

<details>
<summary><strong>p_bEnableManualReference</strong> : BOOL</summary>

Get/Set configuration

```st
PROPERTY p_bEnableManualReference : BOOL
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_bMotorHasBrake</strong> : BOOL</summary>

Get/Set configuration

```st
PROPERTY p_bMotorHasBrake : BOOL
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_bReqPosAfterReference</strong> : BOOL</summary>

Get/Set configuration

```st
PROPERTY p_bReqPosAfterReference : BOOL
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_eSetReferencetype</strong> : <a href="E_CM_Servo_ReferenceSwitchType-%28DUT%29-GSBF_Common">E_CM_Servo_ReferenceSwitchType</a></summary>

Get/Set configuration

```st
PROPERTY p_eSetReferencetype : E_CM_Servo_ReferenceSwitchType
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_fReqPosAfterReference</strong> : LREAL</summary>

Get/Set configuration

```st
PROPERTY p_fReqPosAfterReference : LREAL
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_fSetMaxRefDistance</strong> : LREAL</summary>

Get/Set configuration

```st
PROPERTY p_fSetMaxRefDistance : LREAL
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_fSetMaxTorque</strong> : LREAL</summary>

Get/Set configuration

```st
PROPERTY p_fSetMaxTorque : LREAL
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_fSetReferenceTorque</strong> : LREAL</summary>

Get/Set configuration

```st
PROPERTY p_fSetReferenceTorque : LREAL
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfAlmNotRef</strong> : <a href="ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common">ITF_AlarmHandler_Config</a></summary>

Get/Set configuration

```st
PROPERTY p_itfAlmNotRef : ITF_AlarmHandler_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfAlmRefRunning</strong> : <a href="ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common">ITF_AlarmHandler_Config</a></summary>

Get/Set configuration

```st
PROPERTY p_itfAlmRefRunning : ITF_AlarmHandler_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfAlmRefToLong</strong> : <a href="ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common">ITF_AlarmHandler_Config</a></summary>

Get/Set configuration

```st
PROPERTY p_itfAlmRefToLong : ITF_AlarmHandler_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfAlmServoDrive</strong> : <a href="ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common">ITF_AlarmHandler_Config</a></summary>

Get/Set configuration

```st
PROPERTY p_itfAlmServoDrive : ITF_AlarmHandler_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfDtReference</strong> : <a href="ITF_DigitalInput_Config-%28ITF%29-GSBF_Common">ITF_DigitalInput_Config</a></summary>

Get/Set configuration

```st
PROPERTY p_itfDtReference : ITF_DigitalInput_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_tmReferenceTimeOut</strong> : TIME</summary>

Get/Set configuration

```st
PROPERTY p_tmReferenceTimeOut : TIME
```

**Access:** Read/Write

</details>

