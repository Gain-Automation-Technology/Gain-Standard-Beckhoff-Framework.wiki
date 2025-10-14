# FB_LoggerToFile (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Logging/FB_LoggerToFile.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Logging/FB_LoggerToFile.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Locals](#locals)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class FB_LoggerToFile {
        +i_sFileName: STRING(254)
        +i_sFileExtension: STRING(3)
        +i_sDirectory: STRING(254)
        +i_sHeader: STRING(254)
        +i_sSeperationChars: STRING(5) = ', '
        +i_nMaxBufferFlushIntervalMs: UINT = 60000
        +q_nErrorCode: UDINT
        +m_AddBoolParam()
        +m_AddIntParam()
        +m_AddRealParam()
        +m_AddRealParamRound()
        +m_AddStringParam()
        +m_AddUIntParam()
        +m_AddWordParam()
        +m_InitEmptyLogString()
        +m_InitLogString()
        +m_LogDirect()
        +m_Main()
        +m_WriteStringToLog()
        +m_AddHmi(): BOOL
    }

    class FB_Base {
    }

    FB_LoggerToFile --|> FB_Base : extends
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: —
# !

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_sFileName` |`STRING(254)`| `` |  |
| `i_sFileExtension` |`STRING(3)`| `` |  |
| `i_sDirectory` |`STRING(254)`| `` |  |
| `i_sHeader` |`STRING(254)`| `` |  |
| `i_sSeperationChars` |`STRING(5)`| `&#39;, &#39;` | Select &#39;$t&#39; for tab. |
| `i_nMaxBufferFlushIntervalMs` |`UINT`| `60000` | [ms] Maximum interval after which buffer is flushed to file. |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_nErrorCode` |`UDINT`| `` | Error code |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bBufferA` |`BOOL`| `` |  |
| `s_bFirstParam` |`BOOL`| `` | used for adding parameters to logstring |
| `s_sLogString` |`STRING(1000)`| `` | filled by methods m_Add&lt;type&gt;Param |
| `s_nBufferPointer` |`DWORD`| `` |  |
| `s_anWriteBufferA` |`ARRAY[0..20000] OF BYTE`| `` |  |
| `s_anWriteBufferB` |`ARRAY[0..20000] OF BYTE`| `` |  |
| `s_nDayOfWeek` |`WORD`| `` | Day and time |
| `s_nDayOfMonth` |`WORD`| `` |  |
| `s_nLastDayOfWeek` |`WORD`| `` |  |
| `s_nLastDayOfMonth` |`WORD`| `` |  |
| `s_sTimeString` |`STRING(30)`| `` |  |
| `s_sHeader` |`STRING(254)`| `` |  |
| `s_sFullPathAndFileName` |`STRING(254)`| `` | Path &amp; filename from file to open |


## Methods

<details>
<summary><strong>_m_AddParam</strong></summary>

Method to add parameters to logger.
Takes parameters name and value as input.
Returns TRUE when parameters is added.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sParamName` | `STRING(254)` | INPUT |  |
| `i_sValue` | `STRING(254)` | INPUT |  |

</details>

<details>
<summary><strong>_m_BufferToFile</strong> → BOOL</summary>

Method to write the buffer to a file.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bExecute` | `BOOL` | INPUT |  |
| `i_pAdr` | `PVOID` | INPUT |  |
| `i_nSize` | `UDINT` | INPUT |  |

#### Returns
**BOOL**

</details>

<details>
<summary><strong>m_AddBoolParam</strong></summary>

Method to add BOOL parameter to logger.
Takes parameter name and value as input.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sParamName` | `STRING` | INPUT |  |
| `i_bValue` | `BOOL` | INPUT |  |

</details>

<details>
<summary><strong>m_AddIntParam</strong></summary>

Method to add INT parameter to logger.
Takes parameter name and value as input.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sParamName` | `STRING` | INPUT |  |
| `i_nValue` | `LINT` | INPUT |  |

</details>

<details>
<summary><strong>m_AddRealParam</strong></summary>

Method to add REAL parameter to logger.
Takes parameter name and value as input.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sParamName` | `STRING` | INPUT |  |
| `i_fValue` | `LREAL` | INPUT |  |

</details>

<details>
<summary><strong>m_AddRealParamRound</strong></summary>

Method to add rounded REAL parameter to logger.
Takes parameter name, parameters value and number of decimals parameter has to be rounded to as input.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sParamName` | `STRING` | INPUT |  |
| `i_fValue` | `LREAL` | INPUT |  |
| `i_nNumerOfDecimals` | `INT` | INPUT |  |

</details>

<details>
<summary><strong>m_AddStringParam</strong></summary>

Method to add STRING parameter to logger.
Takes parameter name and value as input.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sParamName` | `STRING` | INPUT |  |
| `i_sValue` | `STRING` | INPUT |  |

</details>

<details>
<summary><strong>m_AddUIntParam</strong></summary>

Method to add UINT parameter to logger.
Takes parameter name and value as input.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sParamName` | `STRING` | INPUT |  |
| `i_nValue` | `ULINT` | INPUT |  |

</details>

<details>
<summary><strong>m_AddWordParam</strong></summary>

Method to add WORD parameter to logger.
Takes parameter name and value as input.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sParamName` | `STRING` | INPUT |  |
| `i_nValue` | `LWORD` | INPUT |  |

</details>

<details>
<summary><strong>m_InitEmptyLogString</strong></summary>

Method to empty the Log string

</details>

<details>
<summary><strong>m_InitLogString</strong></summary>

Method to add the header to the logger.
Takes as input the instance name, the method name, function name and a description.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sInstance` | `STRING(255)` | INPUT |  |
| `i_sMethode` | `STRING(255)` | INPUT |  |
| `i_sDescription` | `STRING(255)` | INPUT |  |

</details>

<details>
<summary><strong>m_LogDirect</strong></summary>

Method that logs the message directly, it only writes the header of the logger without parameters.
As input it takes the severity of the message, the instance name, the method name, function name and a description.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_eSeverity` | `E_LogSeverity` | INPUT |  |
| `i_sInstance` | `STRING(255)` | INPUT |  |
| `i_sMethode` | `STRING(255)` | INPUT |  |
| `i_sDescription` | `STRING(255)` | INPUT |  |

</details>

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB

</details>

<details>
<summary><strong>m_WriteStringToLog</strong></summary>

Method to write the log string containing the header and possible parameters. 
Takes the severity as input.
Returns TRUE if string is written to DB.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_eSeverity` | `E_LogSeverity` | INPUT |  |

</details>

