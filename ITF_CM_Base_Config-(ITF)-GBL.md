
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# ITF_CM_Base_Config (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Base/_Config/ITF_CM_Base_Config.TcIO](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Base/_Config/ITF_CM_Base_Config.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_Base_Config {
        <<interface>>
        +p_bCfgEnable : BOOL
        +p_stCfgEventEntry : TcEventEntry
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_Base_Config interfaceClass
```

## Properties

<details>
<summary><strong>p_bCfgEnable</strong> : BOOL</summary>

Get/Set configuration

```st
PROPERTY p_bCfgEnable : BOOL
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_stCfgEventEntry</strong> : TcEventEntry</summary>

Optional. Event entry

```st
PROPERTY p_stCfgEventEntry : TcEventEntry
```

**Access:** Read/Write

</details>

