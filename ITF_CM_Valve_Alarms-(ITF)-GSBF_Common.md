
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_Valve_Alarms (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve/_Alarms/ITF_CM_Valve_Alarms.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve/_Alarms/ITF_CM_Valve_Alarms.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_Valve_Alarms {
        <<interface>>
        +p_itfAlmFeedbackBothOn : ITF_AlarmHandler
        +p_itfAlmFeedbackOff : ITF_AlarmHandler
        +p_itfAlmFeedbackOn : ITF_AlarmHandler
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_Valve_Alarms:::interfaceClass
```

## Properties

<details>
<summary><strong>p_itfAlmFeedbackBothOn</strong> : <a href="ITF_AlarmHandler-%28ITF%29-GSBF_Common">ITF_AlarmHandler</a></summary>

Get Alarm

```st
PROPERTY p_itfAlmFeedbackBothOn : ITF_AlarmHandler
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfAlmFeedbackOff</strong> : <a href="ITF_AlarmHandler-%28ITF%29-GSBF_Common">ITF_AlarmHandler</a></summary>

Get Alarm

```st
PROPERTY p_itfAlmFeedbackOff : ITF_AlarmHandler
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfAlmFeedbackOn</strong> : <a href="ITF_AlarmHandler-%28ITF%29-GSBF_Common">ITF_AlarmHandler</a></summary>

Get Alarm

```st
PROPERTY p_itfAlmFeedbackOn : ITF_AlarmHandler
```

**Access:** Read

</details>

