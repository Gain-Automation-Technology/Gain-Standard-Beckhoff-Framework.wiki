
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_EM_Base (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/3_Equipment_Modules/Base/_DUTs/ITF_EM_Base.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/3_Equipment_Modules/Base/_DUTs/ITF_EM_Base.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_EM_Base {
        <<interface>>
        +p_bStaEnable : BOOL
        +p_bStaSimulation : BOOL
        +p_itfAlarmCollector : ITF_AlarmCollector
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_EM_Base interfaceClass
```

## Properties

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
<summary><strong>p_itfAlarmCollector</strong> : <a href="ITF_AlarmCollector-%28ITF%29-GSBF_Common">ITF_AlarmCollector</a></summary>

Property to get Alarm Collector status

```st
PROPERTY p_itfAlarmCollector : ITF_AlarmCollector
```

**Access:** Read

</details>

