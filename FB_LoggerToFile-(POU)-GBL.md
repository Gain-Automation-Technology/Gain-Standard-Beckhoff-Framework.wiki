# FB_LoggerToFile (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Logging/FB_LoggerToFile.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Logging/FB_LoggerToFile.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_LoggerToFile {
        +FB_Init() BOOL
        +m_AddParam()
        +m_Finish()
        +m_InitLog()
        +m_Main()
        +m_AddHmi(): BOOL
        +p_bCfgAddColumn_Instance
        +p_bCfgAddColumn_Position
        +p_bCfgAddColumn_PouName
    }

    class FB_Base {
    }

    FB_LoggerToFile --|> FB_Base : extends

    class ITF_FB_LogWriter {
        <<interface>>
    }

    FB_LoggerToFile ..|> ITF_FB_LogWriter : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_FB_LogWriter`

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bBufferA` |`BOOL`| `` |  |
| `s_sLogString` |`STRING(999)`| `` | filled by methods m_Add&lt;type&gt;Param |
| `s_nBufferPointer` |`DWORD`| `` |  |
| `s_anWriteBufferA` |`ARRAY[0..20000] OF BYTE`| `` |  |
| `s_anWriteBufferB` |`ARRAY[0..20000] OF BYTE`| `` |  |
| `s_sActFileNameDate` |`STRING[10]`| `` | Day and time |
| `s_sPrevFileNameDate` |`STRING[10]`| `` |  |
| `s_sFullPathAndFileName` |`T_MaxString`| `` | Path &amp; filename from file to open |
| `s_sHeader` |`STRING(2000)`| `` |  |
| `s_asHeaderParamNames` |`ARRAY[1..20] OF T_MaxString`| `` |  |
| `s_sFileName_Full` |`T_MaxString`| `` |  |
| `s_bCmdCheckForOldFiles` |`BOOL`| `` |  |
| `s_nIndex` |`UINT`| `` |  |
| `s_fbGetLocalTime` |`NT_GetTime`| `` |  |
| `s_stLocalTimeStruct` |`TIMESTRUCT`| `` |  |
| `s_bCfgAddColumn_Instance` |`BOOL`| `TRUE` | Property variables -  You must not read or write these directly, use the property!!! |
| `s_bCfgAddColumn_Position` |`BOOL`| `TRUE` |  |
| `s_bCfgAddColumn_PouName` |`BOOL`| `TRUE` |  |
| `s_bCfgAddColumn_Description` |`BOOL`| `TRUE` |  |
| `s_sCfgFileName` |`T_MaxString`| `` |  |
| `s_sCfgFileExtension` |`STRING(3)`| `` |  |
| `s_sCfgDirectory` |`T_MaxString`| `` |  |
| `s_sCfgSeperationChars` |`STRING(5)`| `&#39;, &#39;` | Select &#39;$t&#39; for tab. |
| `s_nCfgMaxBufferFlushIntervalMs` |`UINT`| `1000` | [ms] Maximum interval after which buffer is flushed to file. |
| `s_nIsErrorCode` |`UDINT`| `` |  |
| `s_nCfgFileLifeTime` |`UDINT`| `` |  |
| `s_eFileInterval` |[E_LogToFile_FileInterval](E_LogToFile_FileInterval-%28DUT%29-GBL)| `` |  |
| `s_eSeverityLevel` |[E_LogSeverity](E_LogSeverity-%28DUT%29-GBL)| `` |  |


## Methods

<details>
<summary><strong>_m_BufferToFile</strong> → BOOL</summary>

Method to write the buffer to a file.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bExecute` | `BOOL` | INPUT |  |
| `i_bCmdNewFile` | `BOOL` | INPUT |  |
| `i_pAdr` | `PVOID` | INPUT |  |
| `i_nSize` | `UDINT` | INPUT |  |

#### Returns
**BOOL**

</details>

<details>
<summary><strong>_m_DeleteFiles</strong> → BOOL</summary>

Delete files

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bReqStart` | `BOOL` | INPUT |  |

#### Returns
**BOOL**

</details>

<details>
<summary><strong>FB_Init</strong> → BOOL</summary>

FB_Init is always available implicitly and it is used primarily for initialization.
The return value is not evaluated. For a specific influence, you can also declare the
methods explicitly and provide additional code there with the standard initialization
code. You can evaluate the return value.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `bInitRetains` | `BOOL` | INPUT |  |
| `bInCopyCode` | `BOOL` | INPUT |  |

#### Returns
**BOOL**

</details>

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
<summary><strong>p_bCfgAddColumn_Instance</strong></summary>

```st
PROPERTY p_bCfgAddColumn_Instance : Add column to logfile *)
```

</details>

<details>
<summary><strong>p_bCfgAddColumn_Position</strong></summary>

```st
PROPERTY p_bCfgAddColumn_Position : Add column to logfile *)
```

</details>

<details>
<summary><strong>p_bCfgAddColumn_PouName</strong></summary>

```st
PROPERTY p_bCfgAddColumn_PouName : Add column to logfile *)
```

</details>

<details>
<summary><strong>p_eCfgFileInterval</strong></summary>

```st
PROPERTY p_eCfgFileInterval
```

</details>

<details>
<summary><strong>p_eSeverityLevel</strong></summary>

```st
PROPERTY p_eSeverityLevel
```

</details>

<details>
<summary><strong>p_nCfgFileLifeTime</strong></summary>

```st
PROPERTY p_nCfgFileLifeTime
```

</details>

<details>
<summary><strong>p_nCfgMaxBufferFlushIntervalMs</strong></summary>

```st
PROPERTY p_nCfgMaxBufferFlushIntervalMs
```

</details>

<details>
<summary><strong>p_nIsErrorCode</strong></summary>

```st
PROPERTY p_nIsErrorCode
```

</details>

<details>
<summary><strong>p_rasCfgHeaderParamNames</strong></summary>

```st
PROPERTY p_rasCfgHeaderParamNames
```

</details>

<details>
<summary><strong>p_sCfgDirectory</strong></summary>

```st
PROPERTY p_sCfgDirectory : \Log\&#39; *)
```

</details>

<details>
<summary><strong>p_sCfgFileExtension</strong></summary>

```st
PROPERTY p_sCfgFileExtension
```

</details>

<details>
<summary><strong>p_sCfgFileName</strong></summary>

```st
PROPERTY p_sCfgFileName
```

</details>

<details>
<summary><strong>p_sCfgSeperationChars</strong></summary>

```st
PROPERTY p_sCfgSeperationChars
```

</details>

