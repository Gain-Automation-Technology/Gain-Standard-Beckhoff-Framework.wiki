
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_Base (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Base/_DUTs/ITF_CM_Base.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Base/_DUTs/ITF_CM_Base.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_Base {
        <<interface>>
        +p_bAlwManualCtrl : bool
        +p_bStaEnable : BOOL
        +p_bStaSimulation : BOOL
        +p_eAlarmState : E_Alarm_Severity
        +p_itfAlarmCollector : ITF_AlarmCollector
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_Base interfaceClass
```

## Properties

<details>
<summary><strong>p_bAlwManualCtrl</strong> : bool</summary>

Get 'Allow Manual Control'  status

```st
PROPERTY p_bAlwManualCtrl : bool
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaEnable</strong> : BOOL</summary>

Get 'Enabled'  status

```st
PROPERTY p_bStaEnable : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaSimulation</strong> : BOOL</summary>

```st
PROPERTY p_bStaSimulation : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_eAlarmState</strong></summary>

Highest active alarm state

```st
PROPERTY p_eAlarmState
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfAlarmCollector</strong></summary>

Get/Set configuration

```st
PROPERTY p_itfAlarmCollector
```

**Access:** Read

</details>

