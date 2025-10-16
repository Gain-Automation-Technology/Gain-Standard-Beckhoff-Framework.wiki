
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_Light_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/Light/_Config/FB_Light_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/Light/_Config/FB_Light_Config.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_Light_Config {
        +m_AddHmi(): BOOL
        +p_itfLight
        +p_tmCfgFlashTimeOff
        +p_tmCfgFlashTimeOn
    }

    class FB_BaseExt_Config {
    }

    FB_Light_Config --|> FB_BaseExt_Config : extends

    class ITF_Light_Config {
        <<interface>>
    }

    FB_Light_Config ..|> ITF_Light_Config : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt_Config](FB_BaseExt_Config-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_Light_Config`


## Properties

<details>
<summary><strong>p_itfLight</strong></summary>

```st
PROPERTY p_itfLight
```

</details>

<details>
<summary><strong>p_tmCfgFlashTimeOff</strong></summary>

```st
PROPERTY p_tmCfgFlashTimeOff
```

</details>

<details>
<summary><strong>p_tmCfgFlashTimeOn</strong></summary>

```st
PROPERTY p_tmCfgFlashTimeOn
```

</details>

