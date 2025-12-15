
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_Valve_Base_Config (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve_Base/_Config/ITF_CM_Valve_Base_Config.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve_Base/_Config/ITF_CM_Valve_Base_Config.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_Valve_Base_Config {
        <<interface>>
        +p_bCfgBiStable : BOOL
        +p_bCfgStateOnError : E_CM_Valve_Base_StateOnError_Type
        +p_tmCfgBiStableDelay : TIME
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_Valve_Base_Config:::interfaceClass
```

## Properties

<details>
<summary><strong>p_bCfgBiStable</strong> : BOOL</summary>

Get/Set configuration

```st
PROPERTY p_bCfgBiStable : BOOL
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_bCfgStateOnError</strong> : <a href="E_CM_Valve_Base_StateOnError_Type-%28DUT%29-GSBF_Common">E_CM_Valve_Base_StateOnError_Type</a></summary>

Get/Set configuration

```st
PROPERTY p_bCfgStateOnError : E_CM_Valve_Base_StateOnError_Type
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_tmCfgBiStableDelay</strong> : TIME</summary>

Get/Set configuration

```st
PROPERTY p_tmCfgBiStableDelay : TIME
```

**Access:** Read/Write

</details>

