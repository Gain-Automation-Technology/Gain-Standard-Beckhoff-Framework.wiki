
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_Motor_Base_Config (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_Motor_Base/_Config/ITF_CM_Motor_Base_Config.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_Motor_Base/_Config/ITF_CM_Motor_Base_Config.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_Motor_Base_Config {
        <<interface>>
        +p_bCfgEnableReverse : BOOL
        +p_tmCfgOutputStartDelay : TIME
        +p_tmCfgReversingDelay : TIME
        +p_tmCfgStartDelay : TIME
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_Motor_Base_Config:::interfaceClass
```

## Properties

<details>
<summary><strong>p_bCfgEnableReverse</strong> : BOOL</summary>

Get/Set configuration

```st
PROPERTY p_bCfgEnableReverse : BOOL
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_tmCfgOutputStartDelay</strong> : TIME</summary>

Get/Set configuration

```st
PROPERTY p_tmCfgOutputStartDelay : TIME
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_tmCfgReversingDelay</strong> : TIME</summary>

Get/Set configuration

```st
PROPERTY p_tmCfgReversingDelay : TIME
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_tmCfgStartDelay</strong> : TIME</summary>

Get/Set configuration

```st
PROPERTY p_tmCfgStartDelay : TIME
```

**Access:** Read/Write

</details>

