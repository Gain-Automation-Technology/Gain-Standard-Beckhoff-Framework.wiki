
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_MotorVFD (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorVFD/_DUTs/ITF_CM_MotorVFD.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorVFD/_DUTs/ITF_CM_MotorVFD.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_MotorVFD {
        <<interface>>
        +p_fActCurrent : LREAL
        +p_fReqRampDown : LREAL
        +p_fReqRampUp : LREAL
        +p_itfAlarms : ITF_CM_MotorVFD_Alarms
        +p_itfConfig : ITF_CM_MotorVFD_Config
        +p_itfHardware : ITF_CM_MotorVFD_Hardware
        +p_itfStatistics : ITF_CM_Motor_Base_Statistics
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_MotorVFD:::interfaceClass
```

## Properties

<details>
<summary><strong>p_fActCurrent</strong> : LREAL</summary>

Actual speed

```st
PROPERTY p_fActCurrent : LREAL
```

**Access:** Read

</details>

<details>
<summary><strong>p_fReqRampDown</strong> : LREAL</summary>

Ramp up time in seconds from minimum output value to maximum output value

```st
PROPERTY p_fReqRampDown : LREAL
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_fReqRampUp</strong> : LREAL</summary>

Ramp up time in seconds from minimum output value to maximum output value

```st
PROPERTY p_fReqRampUp : LREAL
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfAlarms</strong> : <a href="ITF_CM_MotorVFD_Alarms-%28ITF%29-GSBF_Common">ITF_CM_MotorVFD_Alarms</a></summary>

Gets the interface to the alarms

```st
PROPERTY p_itfAlarms : ITF_CM_MotorVFD_Alarms
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfConfig</strong> : <a href="ITF_CM_MotorVFD_Config-%28ITF%29-GSBF_Common">ITF_CM_MotorVFD_Config</a></summary>

Gets the interface to the configuration

```st
PROPERTY p_itfConfig : ITF_CM_MotorVFD_Config
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfHardware</strong> : <a href="ITF_CM_MotorVFD_Hardware-%28ITF%29-GSBF_Common">ITF_CM_MotorVFD_Hardware</a></summary>

Gets the interface to the hardware

```st
PROPERTY p_itfHardware : ITF_CM_MotorVFD_Hardware
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfStatistics</strong> : <a href="ITF_CM_Motor_Base_Statistics-%28ITF%29-GSBF_Common">ITF_CM_Motor_Base_Statistics</a></summary>

Gets the interface to the Statistics

```st
PROPERTY p_itfStatistics : ITF_CM_Motor_Base_Statistics
```

**Access:** Read

</details>

