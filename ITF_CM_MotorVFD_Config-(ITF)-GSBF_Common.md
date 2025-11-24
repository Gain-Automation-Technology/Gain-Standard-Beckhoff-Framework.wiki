
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_MotorVFD_Config (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorVFD/_Config/ITF_CM_MotorVFD_Config.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorVFD/_Config/ITF_CM_MotorVFD_Config.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_MotorVFD_Config {
        <<interface>>
        +p_bCfgEnableActSpeedFeedBack : BOOL
        +p_itfActCurrent : ITF_AnalogInput_Config
        +p_itfActSpeed : ITF_AnalogInput_Config
        +p_itfAlmDriveOverload : ITF_AlarmHandler_Config
        +p_itfAlmThermal : ITF_AlarmHandler_Config
        +p_itfDirection : itf_DigitalOutput_Config
        +p_itfDriveOverload : ITF_DigitalInput_Config
        +p_itfReset : ITF_DigitalOutput_Config
        +p_itfRun : itf_DigitalOutput_Config
        +p_itfSetSpeed : ITF_AnalogOutput_config
        +p_itfThThermOk : itf_DigitalInput_Config
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_MotorVFD_Config interfaceClass
```

## Properties

<details>
<summary><strong>p_bCfgEnableActSpeedFeedBack</strong> : BOOL</summary>

Get/Set configuration

```st
PROPERTY p_bCfgEnableActSpeedFeedBack : BOOL
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfActCurrent</strong></summary>

Get/Set configuration

```st
PROPERTY p_itfActCurrent
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfActSpeed</strong></summary>

Get/Set configuration

```st
PROPERTY p_itfActSpeed
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfAlmDriveOverload</strong></summary>

Get/Set configuration

```st
PROPERTY p_itfAlmDriveOverload
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfAlmThermal</strong></summary>

Get/Set configuration

```st
PROPERTY p_itfAlmThermal
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfDirection</strong></summary>

Get/Set configuration

```st
PROPERTY p_itfDirection
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfDriveOverload</strong></summary>

Get/Set configuration

```st
PROPERTY p_itfDriveOverload
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfReset</strong></summary>

Get/Set configuration

```st
PROPERTY p_itfReset
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfRun</strong></summary>

Get/Set configuration

```st
PROPERTY p_itfRun
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfSetSpeed</strong></summary>

Get/Set configuration

```st
PROPERTY p_itfSetSpeed
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfThThermOk</strong></summary>

Get/Set configuration

```st
PROPERTY p_itfThThermOk
```

**Access:** Read/Write

</details>

