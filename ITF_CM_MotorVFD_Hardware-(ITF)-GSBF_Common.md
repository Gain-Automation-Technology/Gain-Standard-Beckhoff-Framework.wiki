
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_MotorVFD_Hardware (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorVFD/_Hardware/ITF_CM_MotorVFD_Hardware.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorVFD/_Hardware/ITF_CM_MotorVFD_Hardware.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_MotorVFD_Hardware {
        <<interface>>
        +p_itfActCurrent : ITF_AnalogInput
        +p_itfActSpeed : ITF_AnalogInput
        +p_itfDirection : ITF_DigitalOutput
        +p_itfDriveOverload : ITF_DigitalInput
        +p_itfReady : ITF_DigitalInput
        +p_itfReset : ITF_DigitalOutput
        +p_itfRun : ITF_DigitalOutput
        +p_itfSetSpeed : ITF_AnalogOutput
        +p_itfThThermOk : ITF_DigitalInput
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_MotorVFD_Hardware interfaceClass
```

## Properties

<details>
<summary><strong>p_itfActCurrent</strong></summary>

```st
PROPERTY p_itfActCurrent
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfActSpeed</strong></summary>

```st
PROPERTY p_itfActSpeed
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfDirection</strong></summary>

Get/Set hardware interface

```st
PROPERTY p_itfDirection
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfDriveOverload</strong></summary>

```st
PROPERTY p_itfDriveOverload
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfReady</strong></summary>

```st
PROPERTY p_itfReady
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfReset</strong></summary>

```st
PROPERTY p_itfReset
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfRun</strong></summary>

Get/Set hardware interface

```st
PROPERTY p_itfRun
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfSetSpeed</strong></summary>

```st
PROPERTY p_itfSetSpeed
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfThThermOk</strong></summary>

Get/Set hardware interface

```st
PROPERTY p_itfThThermOk
```

**Access:** Read

</details>

