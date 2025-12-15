
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_MotorDol_Alarms (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/_Alarms/ITF_CM_MotorDol_Alarms.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/_Alarms/ITF_CM_MotorDol_Alarms.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_MotorDol_Alarms {
        <<interface>>
        +p_itfAlmFeedbackFwd : ITF_AlarmHandler
        +p_itfAlmFeedbackRev : ITF_AlarmHandler
        +p_itfAlmThermal : ITF_AlarmHandler
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_MotorDol_Alarms:::interfaceClass
```

## Properties

<details>
<summary><strong>p_itfAlmFeedbackFwd</strong> : <a href="ITF_AlarmHandler-%28ITF%29-GSBF_Common">ITF_AlarmHandler</a></summary>

Get/Set alarm interface

```st
PROPERTY p_itfAlmFeedbackFwd : ITF_AlarmHandler
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfAlmFeedbackRev</strong> : <a href="ITF_AlarmHandler-%28ITF%29-GSBF_Common">ITF_AlarmHandler</a></summary>

Get/Set alarm interface

```st
PROPERTY p_itfAlmFeedbackRev : ITF_AlarmHandler
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfAlmThermal</strong> : <a href="ITF_AlarmHandler-%28ITF%29-GSBF_Common">ITF_AlarmHandler</a></summary>

Get/Set alarm interface

```st
PROPERTY p_itfAlmThermal : ITF_AlarmHandler
```

**Access:** Read

</details>

