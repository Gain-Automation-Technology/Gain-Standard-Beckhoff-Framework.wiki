# FB_CM_Base_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Base/_Config/FB_CM_Base_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Base/_Config/FB_CM_Base_Config.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_Base_Config {
        +m_AddHmi(): BOOL
        +p_bCfgEnable
        +p_stCfgEventEntry
    }

    class FB_BaseExt_Config {
    }

    FB_CM_Base_Config --|> FB_BaseExt_Config : extends

    class ITF_CM_Base_Config {
        <<interface>>
    }

    FB_CM_Base_Config ..|> ITF_CM_Base_Config : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt_Config](FB_BaseExt_Config-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_Base_Config`

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bCfgEnable` |`BOOL`| `TRUE` |  |
| `s_stCfgEventEntry` |`TcEventEntry`| `` |  |


## Properties

<details>
<summary><strong>p_bCfgEnable</strong></summary>

```st
PROPERTY p_bCfgEnable
```

</details>

<details>
<summary><strong>p_stCfgEventEntry</strong></summary>

```st
PROPERTY p_stCfgEventEntry
```

</details>

