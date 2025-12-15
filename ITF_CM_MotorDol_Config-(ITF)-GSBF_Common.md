
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_MotorDol_Config (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/_Config/ITF_CM_MotorDol_Config.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/_Config/ITF_CM_MotorDol_Config.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_MotorDol_Config {
        <<interface>>
        +p_itfAlmFeedbackFwd : ITF_AlarmHandler_Config
        +p_itfAlmFeedbackRev : ITF_AlarmHandler_Config
        +p_itfAlmThermal : ITF_AlarmHandler_Config
        +p_itfFbForward : itf_DigitalInput_Config
        +p_itfFbReverse : itf_DigitalInput_Config
        +p_itfForward : itf_DigitalOutput_Config
        +p_itfReverse : itf_DigitalOutput_Config
        +p_itfStart : itf_DigitalOutput_Config
        +p_itfThThermOk : itf_DigitalInput_Config
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_MotorDol_Config:::interfaceClass
```

## Properties

<details>
<summary><strong>p_itfAlmFeedbackFwd</strong> : <a href="ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common">ITF_AlarmHandler_Config</a></summary>

Get/Set configuration

```st
PROPERTY p_itfAlmFeedbackFwd : ITF_AlarmHandler_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfAlmFeedbackRev</strong> : <a href="ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common">ITF_AlarmHandler_Config</a></summary>

Get/Set configuration

```st
PROPERTY p_itfAlmFeedbackRev : ITF_AlarmHandler_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfAlmThermal</strong> : <a href="ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common">ITF_AlarmHandler_Config</a></summary>

Get/Set configuration

```st
PROPERTY p_itfAlmThermal : ITF_AlarmHandler_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfFbForward</strong> : itf_DigitalInput_Config</summary>

Get/Set configuration

```st
PROPERTY p_itfFbForward : itf_DigitalInput_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfFbReverse</strong> : itf_DigitalInput_Config</summary>

Get/Set configuration

```st
PROPERTY p_itfFbReverse : itf_DigitalInput_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfForward</strong> : itf_DigitalOutput_Config</summary>

Get/Set configuration

```st
PROPERTY p_itfForward : itf_DigitalOutput_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfReverse</strong> : itf_DigitalOutput_Config</summary>

Get/Set configuration

```st
PROPERTY p_itfReverse : itf_DigitalOutput_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfStart</strong> : itf_DigitalOutput_Config</summary>

Get/Set configuration

```st
PROPERTY p_itfStart : itf_DigitalOutput_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfThThermOk</strong> : itf_DigitalInput_Config</summary>

Get/Set configuration

```st
PROPERTY p_itfThThermOk : itf_DigitalInput_Config
```

**Access:** Read/Write

</details>

