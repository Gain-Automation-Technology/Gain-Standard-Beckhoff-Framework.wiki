
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_Valve_Config (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve/_Config/ITF_CM_Valve_Config.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve/_Config/ITF_CM_Valve_Config.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_Valve_Config {
        <<interface>>
        +p_itfCfgAlmFeedbackBothOn : ITF_AlarmHandler_Config
        +p_itfCfgAlmFeedbackOff : ITF_AlarmHandler_Config
        +p_itfCfgAlmFeedbackOn : ITF_AlarmHandler_Config
        +p_ItfFeedbackOff : ITF_DigitalInput_Config
        +p_ItfFeedbackOn : ITF_DigitalInput_Config
        +p_itfVvOff : ITF_DigitalOutput_Config
        +p_itfVvOn : ITF_DigitalOutput_Config
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_Valve_Config:::interfaceClass
```

## Properties

<details>
<summary><strong>p_itfCfgAlmFeedbackBothOn</strong> : <a href="ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common">ITF_AlarmHandler_Config</a></summary>

Get/Set configuration

```st
PROPERTY p_itfCfgAlmFeedbackBothOn : ITF_AlarmHandler_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfCfgAlmFeedbackOff</strong> : <a href="ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common">ITF_AlarmHandler_Config</a></summary>

Get/Set configuration

```st
PROPERTY p_itfCfgAlmFeedbackOff : ITF_AlarmHandler_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfCfgAlmFeedbackOn</strong> : <a href="ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common">ITF_AlarmHandler_Config</a></summary>

Get/Set configuration

```st
PROPERTY p_itfCfgAlmFeedbackOn : ITF_AlarmHandler_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_ItfFeedbackOff</strong> : <a href="ITF_DigitalInput_Config-%28ITF%29-GSBF_Common">ITF_DigitalInput_Config</a></summary>

Get/Set configuration

```st
PROPERTY p_ItfFeedbackOff : ITF_DigitalInput_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_ItfFeedbackOn</strong> : <a href="ITF_DigitalInput_Config-%28ITF%29-GSBF_Common">ITF_DigitalInput_Config</a></summary>

Get/Set configuration

```st
PROPERTY p_ItfFeedbackOn : ITF_DigitalInput_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfVvOff</strong> : <a href="ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common">ITF_DigitalOutput_Config</a></summary>

Get/Set configuration

```st
PROPERTY p_itfVvOff : ITF_DigitalOutput_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfVvOn</strong> : <a href="ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common">ITF_DigitalOutput_Config</a></summary>

Get/Set configuration

```st
PROPERTY p_itfVvOn : ITF_DigitalOutput_Config
```

**Access:** Read/Write

</details>

