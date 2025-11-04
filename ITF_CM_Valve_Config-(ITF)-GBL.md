
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# ITF_CM_Valve_Config (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Valve/CM_Valve/_Config/ITF_CM_Valve_Config.TcIO](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Valve/CM_Valve/_Config/ITF_CM_Valve_Config.TcIO)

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
    class ITF_CM_Valve_Config interfaceClass
```

## Properties

<details>
<summary><strong>[p_itfCfgAlmFeedbackBothOn](ITF_AlarmHandler_Config-%28ITF%29-GBL)</strong></summary>

Get/Set configuration

```st
PROPERTY p_itfCfgAlmFeedbackBothOn : ITF_AlarmHandler_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>[p_itfCfgAlmFeedbackOff](ITF_AlarmHandler_Config-%28ITF%29-GBL)</strong></summary>

Get/Set configuration

```st
PROPERTY p_itfCfgAlmFeedbackOff : ITF_AlarmHandler_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>[p_itfCfgAlmFeedbackOn](ITF_AlarmHandler_Config-%28ITF%29-GBL)</strong></summary>

Get/Set configuration

```st
PROPERTY p_itfCfgAlmFeedbackOn : ITF_AlarmHandler_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>[p_ItfFeedbackOff](ITF_DigitalInput_Config-%28ITF%29-GBL)</strong></summary>

Get/Set configuration

```st
PROPERTY p_ItfFeedbackOff : ITF_DigitalInput_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>[p_ItfFeedbackOn](ITF_DigitalInput_Config-%28ITF%29-GBL)</strong></summary>

Get/Set configuration

```st
PROPERTY p_ItfFeedbackOn : ITF_DigitalInput_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>[p_itfVvOff](ITF_DigitalOutput_Config-%28ITF%29-GBL)</strong></summary>

Get/Set configuration

```st
PROPERTY p_itfVvOff : ITF_DigitalOutput_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>[p_itfVvOn](ITF_DigitalOutput_Config-%28ITF%29-GBL)</strong></summary>

Get/Set configuration

```st
PROPERTY p_itfVvOn : ITF_DigitalOutput_Config
```

**Access:** Read/Write

</details>

