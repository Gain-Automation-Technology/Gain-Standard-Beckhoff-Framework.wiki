# FB_LoggerToDB (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Logging/FB_LoggerToDB.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Logging/FB_LoggerToDB.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_LoggerToDB {
        +m_AddParam()
        +m_Finish()
        +m_InitLog()
        +m_Main()
        +m_AddHmi(): BOOL
        +p_eSeverityLevel
        +p_nCfgMaxBufferFlushIntervalMs
        +p_sCfgSeperationChars
    }

    class FB_Base {
    }

    FB_LoggerToDB --|> FB_Base : extends

    class ITF_FB_LogWriter {
        <<interface>>
    }

    FB_LoggerToDB ..|> ITF_FB_LogWriter : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_FB_LogWriter`

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bAddSeperator` |`BOOL`| `` | used for adding parameters to logstring |
| `s_nCycleCnt` |`UDINT`| `` | /Date and time related variables |
| `s_tonTimeOutHandShake` |`TON`| `` |  |
| `s_nBufferPointer` |`DWORD`| `0` | /Texts and pointers |
| `s_bBufferA` |`BOOL`| `TRUE` |  |
| `s_sLogString` |`STRING(999)`| `` | filled by methods m_Add&lt;type&gt;Param |
| `s_anToHmiWriteBufferA` |`ARRAY[0..20000] OF BYTE`| `` | Info to Dataservice |
| `s_anToHmiWriteBufferB` |`ARRAY[0..20000] OF BYTE`| `` |  |
| `s_nToHmiBufferToWrite` |`INT`| `` | 0 = Idle, 1 = A, 2=B |
| `s_nToHmiWriteSize` |`DWORD`| `` |  |
| `s_nFromHmiBufferWriteDone` |`INT`| `` | 0 =&gt; Idle, 1 =&gt; A done, 2 =&gt; B Done |
| `s_sSeperationChars` |`STRING(5)`| `&#39;, &#39;` | Select &#39;$t&#39; for tab. |
| `s_nMaxBufferFlushIntervalMs` |`UINT`| `1000` | [ms] Maximum interval after which buffer is flushed to file. |
| `s_eSeverityLevel` |[E_LogSeverity](E_LogSeverity-%28DUT%29-GBL)| `` |  |


## Methods

<details>
<summary><strong>m_AddParam</strong></summary>

Method to add parameters to logger.
Takes parameters name and value as input.
Returns TRUE when parameters is added.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sParamName` | `T_MaxString` | INPUT |  |
| `i_sValue` | `T_MaxString` | INPUT |  |

</details>

<details>
<summary><strong>m_Finish</strong></summary>

Method to write the log string containing the header and possible parameters. 
Takes the severity as input.
Returns TRUE if string is written to DB.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_eSeverity` | `E_LogSeverity` | INPUT |  |

</details>

<details>
<summary><strong>m_InitLog</strong></summary>

Method to add the header to the logger.
Takes as input the instance name, the method name, function name and a description.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sPosition` | `T_MaxString` | INPUT |  |
| `i_sPouName` | `T_MaxString` | INPUT |  |
| `i_sInstance` | `T_MaxString` | INPUT |  |
| `i_sDescription` | `T_MaxString` | INPUT |  |

</details>

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB

</details>

## Properties

<details>
<summary><strong>p_eSeverityLevel</strong></summary>

```st
PROPERTY p_eSeverityLevel
```

</details>

<details>
<summary><strong>p_nCfgMaxBufferFlushIntervalMs</strong></summary>

```st
PROPERTY p_nCfgMaxBufferFlushIntervalMs
```

</details>

<details>
<summary><strong>p_sCfgSeperationChars</strong></summary>

```st
PROPERTY p_sCfgSeperationChars
```

</details>

