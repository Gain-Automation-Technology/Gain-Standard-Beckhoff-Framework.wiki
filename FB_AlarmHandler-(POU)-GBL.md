
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_AlarmHandler (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/FB_AlarmHandler.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/FB_AlarmHandler.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_AlarmHandler {
        +i_bCmdRaise: BOOL
        +i_sMessage: STRING(Param_Alarms.c_nMaxMessageLength)
        +i_itfAlarmCollector: ITF_AlarmCollector
        +m_AddExtension() BOOL
        +m_CmdClear()
        +m_CmdRaise()
        +m_Main()
        +m_Update()
        +m_AddHmi(): BOOL
        +p_bStaClearable
        +p_bStaEnabled
        +p_bStaRaised
    }

    class FB_BaseExt {
    }

    FB_AlarmHandler --|> FB_BaseExt : extends

    class ITF_AlarmHandler {
        <<interface>>
    }

    FB_AlarmHandler ..|> ITF_AlarmHandler : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt](FB_BaseExt-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_AlarmHandler`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bCmdRaise` |`BOOL`| `` | True: Raise message after delay time |
| `i_sMessage` |`STRING(Param_Alarms.c_nMaxMessageLength)`| `` | Aditional alarm variable/text |
| `i_itfAlarmCollector` |`ITF_AlarmCollector`| `` | Connection to alarm collector |


## Methods

<details>
<summary><strong>_m_InitAlarm</strong> → BOOL;</summary>

Initialize alarm

#### Returns
**BOOL;**

</details>

<details>
<summary><strong>m_AddExtension</strong> → BOOL</summary>

Add a extension to the alarm handler
Returns TRUE when extension is added or is already added
Returns FALSE when extension buffer is full

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_ItfExtension` | `ITF_AlarmHandlerExtension` | INPUT |  |

#### Returns
**BOOL**

</details>

<details>
<summary><strong>m_CmdClear</strong></summary>

Methode to reset the alarm

</details>

<details>
<summary><strong>m_CmdRaise</strong></summary>

Methode to set the alarm with optional message texts, with adjustable delay time

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sMessage` | `STRING(Param_Alarms.c_nMaxMessageLength)` | INPUT |  |

</details>

<details>
<summary><strong>m_Main</strong></summary>

Main method of the Alarm handler

</details>

<details>
<summary><strong>m_Update</strong></summary>

Set value

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdRaise` | `BOOL` | INPUT |  |
| `i_sMessage` | `STRING(Param_Alarms.c_nMaxMessageLength)` | INPUT |  |

</details>

## Properties

<details>
<summary><strong>p_bStaClearable</strong></summary>

```st
PROPERTY p_bStaClearable
```

</details>

<details>
<summary><strong>p_bStaEnabled</strong></summary>

```st
PROPERTY p_bStaEnabled
```

</details>

<details>
<summary><strong>p_bStaRaised</strong></summary>

```st
PROPERTY p_bStaRaised
```

</details>

<details>
<summary><strong>p_eAlarmState</strong></summary>

```st
PROPERTY p_eAlarmState
```

</details>

<details>
<summary><strong>p_itfAlarmCollector</strong></summary>

```st
PROPERTY p_itfAlarmCollector
```

</details>

<details>
<summary><strong>p_itfConfig</strong></summary>

```st
PROPERTY p_itfConfig
```

</details>

<details>
<summary><strong>p_sEventText</strong></summary>

```st
PROPERTY p_sEventText
```

</details>

<details>
<summary><strong>p_stIpSourceInfo</strong></summary>

```st
PROPERTY p_stIpSourceInfo
```

</details>

<details>
<summary><strong>p_tmTimeCleared</strong></summary>

```st
PROPERTY p_tmTimeCleared
```

</details>

<details>
<summary><strong>p_tmTimeRaised</strong></summary>

```st
PROPERTY p_tmTimeRaised
```

</details>

