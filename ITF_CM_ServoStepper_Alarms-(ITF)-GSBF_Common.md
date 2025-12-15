
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_ServoStepper_Alarms (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoStepper/_Alarms/ITF_CM_ServoStepper_Alarms.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoStepper/_Alarms/ITF_CM_ServoStepper_Alarms.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_ServoStepper_Alarms {
        <<interface>>
        +p_itfAlmNotRef : ITF_AlarmHandler
        +p_itfAlmRefRunning : ITF_AlarmHandler
        +p_itfAlmRefToLong : ITF_AlarmHandler
        +p_itfAlmServoDrive : ITF_AlarmHandler
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_ServoStepper_Alarms:::interfaceClass
```

## Properties

<details>
<summary><strong>p_itfAlmNotRef</strong> : <a href="ITF_AlarmHandler-%28ITF%29-GSBF_Common">ITF_AlarmHandler</a></summary>

Get/Set alarm interface

```st
PROPERTY p_itfAlmNotRef : ITF_AlarmHandler
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfAlmRefRunning</strong> : <a href="ITF_AlarmHandler-%28ITF%29-GSBF_Common">ITF_AlarmHandler</a></summary>

Get/Set alarm interface

```st
PROPERTY p_itfAlmRefRunning : ITF_AlarmHandler
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfAlmRefToLong</strong> : <a href="ITF_AlarmHandler-%28ITF%29-GSBF_Common">ITF_AlarmHandler</a></summary>

Get/Set alarm interface

```st
PROPERTY p_itfAlmRefToLong : ITF_AlarmHandler
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfAlmServoDrive</strong> : <a href="ITF_AlarmHandler-%28ITF%29-GSBF_Common">ITF_AlarmHandler</a></summary>

Get/Set alarm interface

```st
PROPERTY p_itfAlmServoDrive : ITF_AlarmHandler
```

**Access:** Read

</details>

