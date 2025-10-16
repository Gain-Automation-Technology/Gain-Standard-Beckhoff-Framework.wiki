
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_AlarmHandler_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/_DUTs/FB_AlarmHandler_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/_DUTs/FB_AlarmHandler_Config.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_AlarmHandler_Config {
        +m_AddHmi(): BOOL
        +p_bCfgAutoReset
        +p_bCfgEnable
        +p_eCfgSeverity
    }

    class FB_Base {
    }

    FB_AlarmHandler_Config --|> FB_Base : extends

    class ITF_AlarmHandler_Config {
        <<interface>>
    }

    FB_AlarmHandler_Config ..|> ITF_AlarmHandler_Config : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_AlarmHandler_Config`


## Properties

<details>
<summary><strong>p_bCfgAutoReset</strong></summary>

```st
PROPERTY p_bCfgAutoReset
```

</details>

<details>
<summary><strong>p_bCfgEnable</strong></summary>

```st
PROPERTY p_bCfgEnable
```

</details>

<details>
<summary><strong>p_eCfgSeverity</strong></summary>

```st
PROPERTY p_eCfgSeverity : = &#39;call&#39;}
```

</details>

<details>
<summary><strong>p_nCfgId</strong></summary>

```st
PROPERTY p_nCfgId
```

</details>

<details>
<summary><strong>p_stCfgEventEntry</strong></summary>

```st
PROPERTY p_stCfgEventEntry
```

</details>

<details>
<summary><strong>p_tmCfgDelay</strong></summary>

```st
PROPERTY p_tmCfgDelay
```

</details>

