
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_CM_Valve_Base_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Valve/CM_Valve_Base/_Config/FB_CM_Valve_Base_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Valve/CM_Valve_Base/_Config/FB_CM_Valve_Base_Config.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_Valve_Base_Config {
        +m_AddHmi(): BOOL
        +p_bCfgBiStable
        +p_bCfgStateOnError
        +p_tmCfgBiStableDelay
    }

    class FB_CM_Base_Config {
    }

    FB_CM_Valve_Base_Config --|> FB_CM_Base_Config : extends

    class ITF_CM_Valve_Base_Config {
        <<interface>>
    }

    FB_CM_Valve_Base_Config ..|> ITF_CM_Valve_Base_Config : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Base_Config](FB_CM_Base_Config-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_Valve_Base_Config`


## Properties

<details>
<summary><strong>p_bCfgBiStable</strong></summary>

```st
PROPERTY p_bCfgBiStable
```

</details>

<details>
<summary><strong>p_bCfgStateOnError</strong></summary>

```st
PROPERTY p_bCfgStateOnError
```

</details>

<details>
<summary><strong>p_tmCfgBiStableDelay</strong></summary>

```st
PROPERTY p_tmCfgBiStableDelay
```

</details>

