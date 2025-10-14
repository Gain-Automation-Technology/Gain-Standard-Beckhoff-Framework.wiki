# FB_GBL_Logger (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Logging/FB_GBL_Logger.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Logging/FB_GBL_Logger.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Locals](#locals)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class FB_GBL_Logger {
        +i_eType: E_LogType = E_LogType.Output
        +i_eLogSeverityLevel: E_LogSeverity = E_LogSeverity.Error
        +i_sFileName: STRING(254)
        +i_sFileExtension: STRING(3)
        +i_sDirectory: STRING(254)
        +i_sSeperationChars: STRING(5) = ', '
        +i_nMaxBufferFlushIntervalMs: UINT = 60000
        +q_nErrorCode_FileLogger: UDINT
        +q_nErrorCode_DBLogger: UDINT
        +q_nErrorCode_OutputLogger: UDINT
        +m_AddBoolParam()
        +m_AddIntParam()
        +m_AddRealParam()
        +m_AddStringParam()
        +m_AddWordParam()
        +m_InitLogString()
        +m_LogDirect()
        +m_Main()
        +m_WriteLogString()
        +m_AddHmi(): BOOL
    }

    class FB_Base {
    }

    FB_GBL_Logger --|> FB_Base : extends
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: —


## Related Components

This POU uses the following components:- `E_LogSeverity`- `E_LogType`- `FB_LoggerToDB`- `FB_LoggerToFile`- `FB_LoggerToOutput`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_eType` |`E_LogType`| `E_LogType.Output` |  |
| `i_eLogSeverityLevel` |[E_LogSeverity](E_LogSeverity-%28DUT%29-GBL)| `E_LogSeverity.Error` |  |
| `i_sFileName` |`STRING(254)`| `` |  |
| `i_sFileExtension` |`STRING(3)`| `` |  |
| `i_sDirectory` |`STRING(254)`| `` |  |
| `i_sSeperationChars` |`STRING(5)`| `&#39;, &#39;` | Select &#39;$t&#39; for tab. |
| `i_nMaxBufferFlushIntervalMs` |`UINT`| `60000` | [ms] Maximum interval after which time buffer is flushed to file. |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_nErrorCode_FileLogger` |`UDINT`| `` |  |
| `q_nErrorCode_DBLogger` |`UDINT`| `` |  |
| `q_nErrorCode_OutputLogger` |`UDINT`| `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fbFileLogger` |`FB_LoggerToFile`| `` |  |
| `s_fbDBLogger` |`FB_LoggerToDB`| `` |  |
| `s_fbOutputLogger` |`FB_LoggerToOutput`| `` |  |


## Methods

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

Main method of the FB.

</details>

<details>
<summary><strong>m_WriteLogString</strong></summary>

Method to write the log string containing the header and possible parameters. 
Takes the severity as input.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_eSeverity` | `E_LogSeverity` | INPUT |  |

</details>

