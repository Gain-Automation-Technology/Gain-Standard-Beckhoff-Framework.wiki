# FB_AlarmHandler_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/_DUTs/FB_AlarmHandler_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/_DUTs/FB_AlarmHandler_Config.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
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

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bCfgEnable` |`BOOL`| `TRUE` | Enable of the alarm |
| `s_tmCfgDelay` |`TIME`| `T#0MS` | Alarm delay time (T#s) |
| `s_eCfgSeverity` |[E_Alarm_Severity](E_Alarm_Severity-%28DUT%29-GBL)| `E_Alarm_Severity.None` | Alarm serverity. |
| `s_bCfgAutoReset` |`BOOL`| `FALSE` | Alarm will reset itself when CmdRaise is inactive |
| `s_stCfgEventEntry` |`TcEventEntry`| `TC_EVENTS.GBL_TcAlarm.Event` | Optional. Event entry |
| `s_nCfgId` |`LINT`| `0` | Optional ID for other Hmi&#39;s than Twincat |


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

