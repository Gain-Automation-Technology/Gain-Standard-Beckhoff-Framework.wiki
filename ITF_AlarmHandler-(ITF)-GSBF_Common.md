
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_AlarmHandler (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/_DUTs/ITF_AlarmHandler.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/_DUTs/ITF_AlarmHandler.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_AlarmHandler {
        <<interface>>
        +p_bStaClearable : BOOL
        +p_bStaEnabled : BOOL
        +p_bStaRaised : BOOL
        +p_eAlarmState : E_Alarm_Severity
        +p_itfAlarmCollector : ITF_AlarmCollector
        +p_itfConfig : ITF_AlarmHandler_Config
        +p_sEventText : STRING(255)
        +p_stIpSourceInfo : I_TcSourceInfo
        +p_tmTimeCleared : LTIME
        +p_tmTimeRaised : LTIME
        +m_AddExtension() BOOL
        +m_CmdClear()
        +m_CmdRaise()
        +m_Update()
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_AlarmHandler:::interfaceClass
```

## Methods

<details>
<summary><strong>m_AddExtension</strong> → BOOL</summary>

Auto-generated description for AddExtension (returns BOOL).

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_ItfExtension` | [ITF_AlarmHandlerExtension](ITF_AlarmHandlerExtension-%28ITF%29-GSBF_Common) | INPUT |  |

#### Returns
**BOOL** - s BOOL).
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
| `i_sMessage` | `STRING(Param_Alarms.c_nMaxMessageLength)` | INPUT | Aditional alarm variable/text |

</details>

<details>
<summary><strong>m_Update</strong></summary>

Auto-generated description for Update.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdRaise` | `BOOL` | INPUT | True: Raise message after delay time |
| `i_sMessage` | `STRING(Param_Alarms.c_nMaxMessageLength)` | INPUT | Aditional alarm variable/text |

</details>

## Properties

<details>
<summary><strong>p_bStaClearable</strong> : BOOL</summary>

Alarm can be cleared

```st
PROPERTY p_bStaClearable : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaEnabled</strong> : BOOL</summary>

Alarm is enabled

```st
PROPERTY p_bStaEnabled : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaRaised</strong> : BOOL</summary>

If true, the alarm is raised/active.

```st
PROPERTY p_bStaRaised : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_eAlarmState</strong> : <a href="E_Alarm_Severity-%28DUT%29-GSBF_Common">E_Alarm_Severity</a></summary>

Active alarm state

```st
PROPERTY p_eAlarmState : E_Alarm_Severity
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfAlarmCollector</strong> : <a href="ITF_AlarmCollector-%28ITF%29-GSBF_Common">ITF_AlarmCollector</a></summary>

Gets the interface to the configuration

```st
PROPERTY p_itfAlarmCollector : ITF_AlarmCollector
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfConfig</strong> : <a href="ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common">ITF_AlarmHandler_Config</a></summary>

Gets the interface to the configuration

```st
PROPERTY p_itfConfig : ITF_AlarmHandler_Config
```

**Access:** Read

</details>

<details>
<summary><strong>p_sEventText</strong> : STRING(255)</summary>

Additional event text of the alarm

```st
PROPERTY p_sEventText : STRING(255)
```

**Access:** Read

</details>

<details>
<summary><strong>p_stIpSourceInfo</strong> : I_TcSourceInfo</summary>

Interface to the alarm source

```st
PROPERTY p_stIpSourceInfo : I_TcSourceInfo
```

**Access:** Read

</details>

<details>
<summary><strong>p_tmTimeCleared</strong> : LTIME</summary>

Tiime when alarm is cleared

```st
PROPERTY p_tmTimeCleared : LTIME
```

**Access:** Read

</details>

<details>
<summary><strong>p_tmTimeRaised</strong> : LTIME</summary>

Time when alarm is raised

```st
PROPERTY p_tmTimeRaised : LTIME
```

**Access:** Read

</details>

