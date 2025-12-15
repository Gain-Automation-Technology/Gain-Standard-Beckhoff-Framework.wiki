
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_Encoder_Base_Config (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/_Config/ITF_CM_Encoder_Base_Config.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/_Config/ITF_CM_Encoder_Base_Config.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_Encoder_Base_Config {
        <<interface>>
        +p_bEnableCalibration : BOOL
        +p_eAxisType : E_CM_Encoder_AxisType
        +p_fSetReferencePos : LREAL
        +p_itfAlmAxis : ITF_AlarmHandler_Config
        +p_itfAlmServoCommand : ITF_AlarmHandler_Config
        +p_itfAlmWriteEncoderOffset : ITF_AlarmHandler_Config
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_Encoder_Base_Config:::interfaceClass
```

## Properties

<details>
<summary><strong>p_bEnableCalibration</strong> : BOOL</summary>

Get/Set configuration

```st
PROPERTY p_bEnableCalibration : BOOL
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_eAxisType</strong> : <a href="E_CM_Encoder_AxisType-%28DUT%29-GSBF_Common">E_CM_Encoder_AxisType</a></summary>

Get/Set configuration

```st
PROPERTY p_eAxisType : E_CM_Encoder_AxisType
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_fSetReferencePos</strong> : LREAL</summary>

Get/Set configuration

```st
PROPERTY p_fSetReferencePos : LREAL
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfAlmAxis</strong> : <a href="ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common">ITF_AlarmHandler_Config</a></summary>

Get/Set configuration

```st
PROPERTY p_itfAlmAxis : ITF_AlarmHandler_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfAlmServoCommand</strong> : <a href="ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common">ITF_AlarmHandler_Config</a></summary>

Get/Set configuration

```st
PROPERTY p_itfAlmServoCommand : ITF_AlarmHandler_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfAlmWriteEncoderOffset</strong> : <a href="ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common">ITF_AlarmHandler_Config</a></summary>

Get/Set configuration

```st
PROPERTY p_itfAlmWriteEncoderOffset : ITF_AlarmHandler_Config
```

**Access:** Read/Write

</details>

