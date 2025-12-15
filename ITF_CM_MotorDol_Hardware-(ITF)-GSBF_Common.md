
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_MotorDol_Hardware (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/_Hardware/ITF_CM_MotorDol_Hardware.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/_Hardware/ITF_CM_MotorDol_Hardware.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_MotorDol_Hardware {
        <<interface>>
        +p_itfFbForward : ITF_DigitalInput
        +p_itfFbReverse : ITF_DigitalInput
        +p_itfForward : ITF_DigitalOutput
        +p_itfReverse : ITF_DigitalOutput
        +p_itfStart : ITF_DigitalOutput
        +p_itfThThermOk : ITF_DigitalInput
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_MotorDol_Hardware:::interfaceClass
```

## Properties

<details>
<summary><strong>p_itfFbForward</strong> : <a href="ITF_DigitalInput-%28ITF%29-GSBF_Common">ITF_DigitalInput</a></summary>

Get/Set hardware interface

```st
PROPERTY p_itfFbForward : ITF_DigitalInput
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfFbReverse</strong> : <a href="ITF_DigitalInput-%28ITF%29-GSBF_Common">ITF_DigitalInput</a></summary>

Get/Set hardware interface

```st
PROPERTY p_itfFbReverse : ITF_DigitalInput
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfForward</strong> : <a href="ITF_DigitalOutput-%28ITF%29-GSBF_Common">ITF_DigitalOutput</a></summary>

Get/Set hardware interface

```st
PROPERTY p_itfForward : ITF_DigitalOutput
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfReverse</strong> : <a href="ITF_DigitalOutput-%28ITF%29-GSBF_Common">ITF_DigitalOutput</a></summary>

Get/Set hardware interface

```st
PROPERTY p_itfReverse : ITF_DigitalOutput
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfStart</strong> : <a href="ITF_DigitalOutput-%28ITF%29-GSBF_Common">ITF_DigitalOutput</a></summary>

Get/Set hardware interface

```st
PROPERTY p_itfStart : ITF_DigitalOutput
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

