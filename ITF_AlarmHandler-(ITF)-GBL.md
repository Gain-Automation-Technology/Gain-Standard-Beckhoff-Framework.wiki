# ITF_AlarmHandler (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/_DUTs/ITF_AlarmHandler.TcIO](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/_DUTs/ITF_AlarmHandler.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_AlarmHandler {
        <<interface>>
        +p_bStaActive : BOOL
        +p_bStaCmdSet : BOOL
        +p_itfActMsgVar1 : REFERENCE TO fb_TcSourceInfo;
        +p_itfActMsgVar2 : REFERENCE TO FB_TcSourceInfo;
        +p_itfActMsgVar3 : REFERENCE TO FB_TcSourceInfo;
        +p_itfSourceInfo : reference to fb_TcSourceInfo;
        +p_nActActivationTime : T_DCTIME64
        +p_nActID : UDINT
        +p_rstConfig : REFERENCE TO ST_AlarmHandler_Config
        +p_sActMsgVar1 : STRING(c_nMaxMessegeLength)
        +m_CmdActivate()
        +m_CmdReset()
        +m_CmdSet()
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_AlarmHandler interfaceClass
```

## Methods

<details>
<summary><strong>m_CmdActivate</strong></summary>

Methode to set the alarm with optional message texts, without delay time

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sMsgVar1` | `STRING(c_nMaxMessegeLength)` | INPUT |  |
| `i_sMsgVar2` | `STRING(c_nMaxMessegeLength)` | INPUT |  |
| `i_sMsgVar3` | `STRING(c_nMaxMessegeLength)` | INPUT |  |

</details>

<details>
<summary><strong>m_CmdReset</strong></summary>

Methode to reset the alarm

</details>

<details>
<summary><strong>m_CmdSet</strong></summary>

Methode to set the alarm with optional message texts, with adjustable delay time

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sMsgVar1` | `STRING(c_nMaxMessegeLength)` | INPUT |  |
| `i_sMsgVar2` | `STRING(c_nMaxMessegeLength)` | INPUT |  |
| `i_sMsgVar3` | `STRING(c_nMaxMessegeLength)` | INPUT |  |

</details>

## Properties

<details>
<summary><strong>p_bStaActive</strong></summary>

If true, the alarm is active.

```st
PROPERTY p_bStaActive : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaCmdSet</strong></summary>

If true, the alarm is set (it may not yet be active, because of the delay time)

```st
PROPERTY p_bStaCmdSet : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfActMsgVar1</strong></summary>

Actual first message text

```st
PROPERTY p_itfActMsgVar1 : REFERENCE TO fb_TcSourceInfo;
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfActMsgVar2</strong></summary>

Actual first message text

```st
PROPERTY p_itfActMsgVar2 : REFERENCE TO FB_TcSourceInfo;
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfActMsgVar3</strong></summary>

Actual first message text

```st
PROPERTY p_itfActMsgVar3 : REFERENCE TO FB_TcSourceInfo;
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfSourceInfo</strong></summary>

Location specification

```st
PROPERTY p_itfSourceInfo : reference to fb_TcSourceInfo;
```

**Access:** Read

</details>

<details>
<summary><strong>p_nActActivationTime</strong></summary>

Actual time at activation of alarm

```st
PROPERTY p_nActActivationTime : T_DCTIME64
```

**Access:** Read

</details>

<details>
<summary><strong>p_nActID</strong></summary>

Identification number of the AlarmHandler. Unique number within an AlarmCollector

```st
PROPERTY p_nActID : UDINT
```

**Access:** Read

</details>

<details>
<summary><strong>p_rstConfig</strong></summary>

Reference to the configuration struct of the alarm handler

```st
PROPERTY p_rstConfig : REFERENCE TO ST_AlarmHandler_Config
```

**Access:** Read

</details>

<details>
<summary><strong>p_sActMsgVar1</strong></summary>

Actual first message text

```st
PROPERTY p_sActMsgVar1 : STRING(c_nMaxMessegeLength)
```

**Access:** Read

</details>

<details>
<summary><strong>p_sActMsgVar2</strong></summary>

Actual second message text

```st
PROPERTY p_sActMsgVar2 : STRING(c_nMaxMessegeLength)
```

**Access:** Read

</details>

<details>
<summary><strong>p_sActMsgVar3</strong></summary>

Actual third message text

```st
PROPERTY p_sActMsgVar3 : STRING(c_nMaxMessegeLength)
```

**Access:** Read

</details>

<details>
<summary><strong>p_sStaAlarmTextTranslated</strong></summary>

```st
PROPERTY p_sStaAlarmTextTranslated : STRING
```

**Access:** Read

</details>

