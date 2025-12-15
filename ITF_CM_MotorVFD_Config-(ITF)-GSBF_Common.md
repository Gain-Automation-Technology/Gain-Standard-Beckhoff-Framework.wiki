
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
    class ITF_CM_MotorVFD_Config:::interfaceClass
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
<summary><strong>p_itfActCurrent</strong> : <a href="ITF_AnalogInput_Config-%28ITF%29-GSBF_Common">ITF_AnalogInput_Config</a></summary>

Get/Set configuration

```st
PROPERTY p_itfActCurrent : ITF_AnalogInput_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfActSpeed</strong> : <a href="ITF_AnalogInput_Config-%28ITF%29-GSBF_Common">ITF_AnalogInput_Config</a></summary>

Get/Set configuration

```st
PROPERTY p_itfActSpeed : ITF_AnalogInput_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfAlmDriveOverload</strong> : <a href="ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common">ITF_AlarmHandler_Config</a></summary>

Get/Set configuration

```st
PROPERTY p_itfAlmDriveOverload : ITF_AlarmHandler_Config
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
<summary><strong>p_itfDirection</strong> : itf_DigitalOutput_Config</summary>

Get/Set configuration

```st
PROPERTY p_itfDirection : itf_DigitalOutput_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfDriveOverload</strong> : <a href="ITF_DigitalInput_Config-%28ITF%29-GSBF_Common">ITF_DigitalInput_Config</a></summary>

Get/Set configuration

```st
PROPERTY p_itfDriveOverload : ITF_DigitalInput_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfReset</strong> : <a href="ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common">ITF_DigitalOutput_Config</a></summary>

Get/Set configuration

```st
PROPERTY p_itfReset : ITF_DigitalOutput_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfRun</strong> : itf_DigitalOutput_Config</summary>

Get/Set configuration

```st
PROPERTY p_itfRun : itf_DigitalOutput_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfSetSpeed</strong> : <a href="ITF_AnalogOutput_config-%28ITF%29-GSBF_Common">ITF_AnalogOutput_config</a></summary>

Get/Set configuration

```st
PROPERTY p_itfSetSpeed : ITF_AnalogOutput_config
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

