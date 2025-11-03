
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Logging/FB_LoggerToFile.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Logging/FB_LoggerToFile.TcPOU)

# FB_LoggerToFile (FUNCTION_BLOCK)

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
        +s_bBufferA : BOOL
        +s_sLogString : STRING(999)
        +s_nBufferPointer : DWORD
        +s_anWriteBufferA : ARRAY[0..20000] OF BYTE
        +s_anWriteBufferB : ARRAY[0..20000] OF BYTE
        +s_sActFileNameDate : STRING[10]
        +s_sPrevFileNameDate : STRING[10]
        +s_sFullPathAndFileName : T_MaxString
        +s_sHeader : STRING(2000)
        +s_asHeaderParamNames : ARRAY[1..20] OF T_MaxString
        +s_sFileName_Full : T_MaxString
        +s_bCmdCheckForOldFiles : BOOL
        +s_nIndex : UINT
        +s_fbGetLocalTime : NT_GetTime
        +s_stLocalTimeStruct : TIMESTRUCT
        +s_bCfgAddColumn_Instance : BOOL
        +s_bCfgAddColumn_Position : BOOL
        +s_bCfgAddColumn_PouName : BOOL
        +s_bCfgAddColumn_Description : BOOL
        +s_sCfgFileName : T_MaxString
        +s_sCfgFileExtension : STRING(3)
        +s_sCfgDirectory : T_MaxString
        +s_sCfgSeperationChars : STRING(5)
        +s_nCfgMaxBufferFlushIntervalMs : UINT
        +s_nIsErrorCode : UDINT
        +s_nCfgFileLifeTime : UDINT
        +s_eFileInterval : E_LogToFile_FileInterval
        +s_eSeverityLevel : E_LogSeverity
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

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| FB_Init | Method | BOOL | FB_LoggerToFile | FB_Init is always available implicitly and it is used primarily for initialization. The return value is not evaluated. For a specific influence, you can also declare the methods explicitly and provide additional code there with the standard initialization code. You can evaluate the return value. |
| m_AddParam | Method |  | FB_LoggerToFile | Method to add parameters to logger. Takes parameters name and value as input. Returns TRUE when parameters is added. |
| m_Finish | Method |  | FB_LoggerToFile | Method to write the log string containing the header and possible parameters.  Takes the severity as input. Returns TRUE if string is written to DB. |
| m_InitLog | Method |  | FB_LoggerToFile | Method to add the header to the logger. Takes as input the instance name, the method name, function name and a description. |
| m_Main | Method |  | FB_LoggerToFile | Main method of the FB |
| p_bCfgAddColumn_Instance | Property | BOOL | FB_LoggerToFile | Configuration: Add column to logfile |
| p_bCfgAddColumn_Position | Property | BOOL | FB_LoggerToFile | Configuration: Add column to logfile |
| p_bCfgAddColumn_PouName | Property | BOOL | FB_LoggerToFile | Configuration: Add column to logfile |
| p_eCfgFileInterval | Property | [E_LogToFile_FileInterval](E_LogToFile_FileInterval-%28DUT%29-GBL) | FB_LoggerToFile | Interval on which a new file is created |
| p_eSeverityLevel | Property | [E_LogSeverity](E_LogSeverity-%28DUT%29-GBL) | FB_LoggerToFile | minimum Severity level to log |
| p_nCfgFileLifeTime | Property | UDINT | FB_LoggerToFile | File life time in days, when a file lifes after the file-life-time then it is deleted. 0 = Do not delete files |
| p_nCfgMaxBufferFlushIntervalMs | Property | UINT | FB_LoggerToFile | Maximum time data stays in buffers in ms |
| p_nIsErrorCode | Property | UDINT | FB_LoggerToFile | Errorcode write command |
| p_rasCfgHeaderParamNames | Property | REFERENCE TO ARRAY[1..20] OF T_MaxString | FB_LoggerToFile | Name of the parameter header names. Example &#39;Parameter1&#39; |
| p_sCfgDirectory | Property | T_MaxString | FB_LoggerToFile | Name of the directory. Example &#39;C:\Log\&#39; |
| p_sCfgFileExtension | Property | STRING(3) | FB_LoggerToFile | File name extension Example &#39;csv&#39; |
| p_sCfgFileName | Property | T_MaxString | FB_LoggerToFile | Set the file name without extension and path |
| p_sCfgSeperationChars | Property | STRING(5) | FB_LoggerToFile | Seperation chars between variables. Example &#39;, &#39; |
| p_sInstancePath | Property | T_MaxString | FB_Base |  |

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
