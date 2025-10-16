# FB_LoggerToRemote (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Logging/FB_LoggerToRemote.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Logging/FB_LoggerToRemote.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_LoggerToRemote {
        +m_AddParam()
        +m_Finish()
        +m_InitLog()
        +m_Main()
        +m_AddHmi(): BOOL
        +p_eSeverityLevel
        +p_nId
        +p_nIdReaded
    }

    class FB_Base {
    }

    FB_LoggerToRemote --|> FB_Base : extends

    class ITF_FB_LogWriter {
        <<interface>>
    }

    FB_LoggerToRemote ..|> ITF_FB_LogWriter : implements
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
| `s_astBuffer` |`ARRAY[0..99] OF ST_FB_LoggerToRemote`| `` |  |
| `s_stLogInfo` |[ST_FB_LoggerToRemote](ST_FB_LoggerToRemote-%28DUT%29-GBL)| `` |  |
| `s_nReadIndex` |`UINT`| `` |  |
| `s_nWriteIndex` |`UINT`| `` |  |
| `s_nId` |`UDINT`| `0` |  |
| `s_sSeperationChars` |`STRING(5)`| `&#39;, &#39;` | Select &#39;$t&#39; for tab. |
| `s_stLogData` |[ST_FB_LoggerToRemote](ST_FB_LoggerToRemote-%28DUT%29-GBL)| `` |  |
| `s_nIdReaded` |`UDINT`| `` |  |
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
<summary><strong>p_nId</strong></summary>

```st
PROPERTY p_nId
```

</details>

<details>
<summary><strong>p_nIdReaded</strong></summary>

```st
PROPERTY p_nIdReaded
```

</details>

<details>
<summary><strong>p_sCfgSeperationChars</strong></summary>

```st
PROPERTY p_sCfgSeperationChars
```

</details>

<details>
<summary><strong>p_stLogData</strong></summary>

```st
PROPERTY p_stLogData
```

</details>

