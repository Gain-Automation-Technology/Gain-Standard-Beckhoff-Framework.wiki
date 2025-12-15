
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_ValveAnalog_Config (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_ValveAnalog/_Config/ITF_CM_ValveAnalog_Config.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Valve/CM_ValveAnalog/_Config/ITF_CM_ValveAnalog_Config.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_ValveAnalog_Config {
        <<interface>>
        +p_fInPosMargin : LREAL
        +p_fMaxPosition : LREAL
        +p_fMinPosition : LREAL
        +p_itfCfgaiActPosition : ITF_AnalogInput_Config
        +p_itfCfgAlmFeedbackPosition : ITF_AlarmHandler_Config
        +p_itfCfgAlmNotMoving : ITF_AlarmHandler_Config
        +p_itfCfgaoReqPosition : ITF_AnalogOutput_config
        +p_tmTotalMovingTime : TIME
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_ValveAnalog_Config:::interfaceClass
```

## Properties

<details>
<summary><strong>p_fInPosMargin</strong> : LREAL</summary>

Get/Set configuration

```st
PROPERTY p_fInPosMargin : LREAL
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_fMaxPosition</strong> : LREAL</summary>

Get/Set configuration

```st
PROPERTY p_fMaxPosition : LREAL
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_fMinPosition</strong> : LREAL</summary>

Get/Set configuration

```st
PROPERTY p_fMinPosition : LREAL
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfCfgaiActPosition</strong> : <a href="ITF_AnalogInput_Config-%28ITF%29-GSBF_Common">ITF_AnalogInput_Config</a></summary>

Get/Set configuration

```st
PROPERTY p_itfCfgaiActPosition : ITF_AnalogInput_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfCfgAlmFeedbackPosition</strong> : <a href="ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common">ITF_AlarmHandler_Config</a></summary>

Get/Set configuration

```st
PROPERTY p_itfCfgAlmFeedbackPosition : ITF_AlarmHandler_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfCfgAlmNotMoving</strong> : <a href="ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common">ITF_AlarmHandler_Config</a></summary>

Get/Set configuration

```st
PROPERTY p_itfCfgAlmNotMoving : ITF_AlarmHandler_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfCfgaoReqPosition</strong> : <a href="ITF_AnalogOutput_config-%28ITF%29-GSBF_Common">ITF_AnalogOutput_config</a></summary>

Get/Set configuration

```st
PROPERTY p_itfCfgaoReqPosition : ITF_AnalogOutput_config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_tmTotalMovingTime</strong> : TIME</summary>

Get/Set configuration

```st
PROPERTY p_tmTotalMovingTime : TIME
```

**Access:** Read/Write

</details>

