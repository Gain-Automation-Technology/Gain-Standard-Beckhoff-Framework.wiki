

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# FB_LoggerToFile (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Logging/FB_LoggerToFile.TcPOU](GBL/POUs/5_Auxiliary/Logging/FB_LoggerToFile.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_LoggerToFile {
        +FB_Init()
        +m_AddParam()
        +m_Finish()
        +m_InitLog()
        +m_Main()
        +p_bCfgAddColumn_Instance
        +p_bCfgAddColumn_Position
        +p_bCfgAddColumn_PouName
        +p_eCfgFileInterval
        +p_eSeverityLevel
        +p_nCfgFileLifeTime
        +p_nCfgMaxBufferFlushIntervalMs
        +p_nIsErrorCode
        +p_rasCfgHeaderParamNames
        +p_sCfgDirectory
        +p_sCfgFileExtension
        +p_sCfgFileName
        +p_sCfgSeperationChars
        +p_sInstancePath : FB_Base
    }

    class FB_Base {
    }

    FB_LoggerToFile --|> FB_Base : extends

    class ITF_FB_LogWriter {
        <<interface>>
    }

    FB_LoggerToFile ..|> ITF_FB_LogWriter : implements
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_LoggerToFile | FB_Init | Method | FB_Init is always available implicitly and it is used primarily for initialization. The return value is not evaluated. For a specific influence, you can also declare the methods explicitly and provide additional code there with the standard initialization code. You can evaluate the return value. |
| FB_LoggerToFile | m_AddParam | Method | Method to add parameters to logger. Takes parameters name and value as input. Returns TRUE when parameters is added. |
| FB_LoggerToFile | m_Finish | Method | Method to write the log string containing the header and possible parameters.  Takes the severity as input. Returns TRUE if string is written to DB. |
| FB_LoggerToFile | m_InitLog | Method | Method to add the header to the logger. Takes as input the instance name, the method name, function name and a description. |
| FB_LoggerToFile | m_Main | Method | Main method of the FB |
| FB_LoggerToFile | p_bCfgAddColumn_Instance | Property |  |
| FB_LoggerToFile | p_bCfgAddColumn_Position | Property |  |
| FB_LoggerToFile | p_bCfgAddColumn_PouName | Property |  |
| FB_LoggerToFile | p_eCfgFileInterval | Property |  |
| FB_LoggerToFile | p_eSeverityLevel | Property |  |
| FB_LoggerToFile | p_nCfgFileLifeTime | Property |  |
| FB_LoggerToFile | p_nCfgMaxBufferFlushIntervalMs | Property |  |
| FB_LoggerToFile | p_nIsErrorCode | Property |  |
| FB_LoggerToFile | p_rasCfgHeaderParamNames | Property |  |
| FB_LoggerToFile | p_sCfgDirectory | Property |  |
| FB_LoggerToFile | p_sCfgFileExtension | Property |  |
| FB_LoggerToFile | p_sCfgFileName | Property |  |
| FB_LoggerToFile | p_sCfgSeperationChars | Property |  |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)




## Methods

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
