
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_ServoAX5000_Hardware (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoAX5000/_Hardware/ITF_CM_ServoAX5000_Hardware.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoAX5000/_Hardware/ITF_CM_ServoAX5000_Hardware.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_ServoAX5000_Hardware {
        <<interface>>
        +p_itfDtReference : ITF_DigitalInput
        +p_nActTorque : INT
        +p_nDriveDiagCode : UDINT
        +p_nSetTorque : INT
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_ServoAX5000_Hardware:::interfaceClass
```

## Properties

<details>
<summary><strong>p_itfDtReference</strong> : <a href="ITF_DigitalInput-%28ITF%29-GSBF_Common">ITF_DigitalInput</a></summary>

Get/Set hardware interface

```st
PROPERTY p_itfDtReference : ITF_DigitalInput
```

**Access:** Read

</details>

<details>
<summary><strong>p_nActTorque</strong> : INT</summary>

Get the actual torque the hardware

```st
PROPERTY p_nActTorque : INT
```

**Access:** Read

</details>

<details>
<summary><strong>p_nDriveDiagCode</strong> : UDINT</summary>

Get the drive diagnose from the hardware

```st
PROPERTY p_nDriveDiagCode : UDINT
```

**Access:** Read

</details>

<details>
<summary><strong>p_nSetTorque</strong> : INT</summary>

Get the actual torque the hardware

```st
PROPERTY p_nSetTorque : INT
```

**Access:** Read/Write

</details>

