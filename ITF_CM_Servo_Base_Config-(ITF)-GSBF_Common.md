
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_Servo_Base_Config (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_Servo_Base/_Config/ITF_CM_Servo_Base_Config.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_Servo_Base/_Config/ITF_CM_Servo_Base_Config.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_Servo_Base_Config {
        <<interface>>
        +p_bEnableManualForward : BOOL
        +p_bEnableManualReverse : BOOL
        +p_itfAlmNotReady : ITF_AlarmHandler_Config
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_Servo_Base_Config:::interfaceClass
```

## Properties

<details>
<summary><strong>p_bEnableManualForward</strong> : BOOL</summary>

Get/Set configuration

```st
PROPERTY p_bEnableManualForward : BOOL
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_bEnableManualReverse</strong> : BOOL</summary>

Get/Set configuration

```st
PROPERTY p_bEnableManualReverse : BOOL
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfAlmNotReady</strong> : <a href="ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common">ITF_AlarmHandler_Config</a></summary>

Get/Set configuration

```st
PROPERTY p_itfAlmNotReady : ITF_AlarmHandler_Config
```

**Access:** Read/Write

</details>

