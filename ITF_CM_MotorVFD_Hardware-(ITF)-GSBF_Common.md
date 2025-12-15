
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
    class ITF_CM_MotorVFD_Hardware:::interfaceClass
```

## Properties

<details>
<summary><strong>p_itfActCurrent</strong> : <a href="ITF_AnalogInput-%28ITF%29-GSBF_Common">ITF_AnalogInput</a></summary>

```st
PROPERTY p_itfActCurrent : ITF_AnalogInput
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfActSpeed</strong> : <a href="ITF_AnalogInput-%28ITF%29-GSBF_Common">ITF_AnalogInput</a></summary>

```st
PROPERTY p_itfActSpeed : ITF_AnalogInput
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfDirection</strong> : <a href="ITF_DigitalOutput-%28ITF%29-GSBF_Common">ITF_DigitalOutput</a></summary>

Get/Set hardware interface

```st
PROPERTY p_itfDirection : ITF_DigitalOutput
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfDriveOverload</strong> : <a href="ITF_DigitalInput-%28ITF%29-GSBF_Common">ITF_DigitalInput</a></summary>

```st
PROPERTY p_itfDriveOverload : ITF_DigitalInput
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfReady</strong> : <a href="ITF_DigitalInput-%28ITF%29-GSBF_Common">ITF_DigitalInput</a></summary>

```st
PROPERTY p_itfReady : ITF_DigitalInput
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfReset</strong> : <a href="ITF_DigitalOutput-%28ITF%29-GSBF_Common">ITF_DigitalOutput</a></summary>

```st
PROPERTY p_itfReset : ITF_DigitalOutput
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfRun</strong> : <a href="ITF_DigitalOutput-%28ITF%29-GSBF_Common">ITF_DigitalOutput</a></summary>

Get/Set hardware interface

```st
PROPERTY p_itfRun : ITF_DigitalOutput
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfSetSpeed</strong> : <a href="ITF_AnalogOutput-%28ITF%29-GSBF_Common">ITF_AnalogOutput</a></summary>

```st
PROPERTY p_itfSetSpeed : ITF_AnalogOutput
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfThThermOk</strong> : <a href="ITF_DigitalInput-%28ITF%29-GSBF_Common">ITF_DigitalInput</a></summary>

Get/Set hardware interface

```st
PROPERTY p_itfThThermOk : ITF_DigitalInput
```

**Access:** Read

</details>

