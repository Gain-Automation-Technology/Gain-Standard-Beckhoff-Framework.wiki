
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Logging/FB_LoggerToFile.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Logging/FB_LoggerToFile.TcPOU)


# FB_LoggerToFile (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)

The FunctionBlock FB_LoggerToFile is used to log messages/segments to files.<br>The FB takes the filename, file extension, directory, the header, separation characters and the max buffer interval as input.<br>As output this FB gives back the error code.<br>This FB gives the possibility to create a string containing: instance name, method name, multiple parameters with values etc.<br>This string can then be written to a file.

## Class Diagram
```mermaid
classDiagram
    class FB_LoggerToFile {
        +p_bCfgAddColumn_Instance : BOOL
        +p_bCfgAddColumn_Position : BOOL
        +p_bCfgAddColumn_PouName : BOOL
        +p_eCfgFileInterval : E_LogToFile_FileInterval
        +p_eSeverityLevel : E_LogSeverity
        +p_nCfgFileLifeTime : UDINT
        +p_nCfgMaxBufferFlushIntervalMs : UINT
        +p_nIsErrorCode : UDINT
        +p_rasCfgHeaderParamNames : REFERENCE TO ARRAY[1..20] OF T_MaxString
        +p_sCfgDirectory : T_MaxString
        +p_sCfgFileExtension : STRING(3)
        +p_sCfgFileName : T_MaxString
        +p_sCfgSeparationChars : STRING(5)
        +p_sInstancePath : T_MaxString [FB_Base]
        +FB_Init() : BOOL
        +m_AddParam()
        +m_Finish()
        +m_InitLog()
        +m_Main()
    }

    class FB_Base {
    }

    FB_LoggerToFile --|> FB_Base : extends

    class ITF_FB_LogWriter {
        <<interface>>
    }

    FB_LoggerToFile ..|> ITF_FB_LogWriter : implements
```












## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bCfgAddColumn_Instance` | `BOOL` |  | Configuration: Add column to logfile |
| `p_bCfgAddColumn_Position` | `BOOL` |  | Configuration: Add column to logfile |
| `p_bCfgAddColumn_PouName` | `BOOL` |  | Configuration: Add column to logfile |
| `p_eCfgFileInterval` | `E_LogToFile_FileInterval` |  | Interval on which a new file is created |
| `p_eSeverityLevel` | `E_LogSeverity` |  | minimum Severity level to log |
| `p_nCfgFileLifeTime` | `UDINT` |  | File life time in days, when a file lifes after the file-life-time then it is deleted. 0 = Do not delete files |
| `p_nCfgMaxBufferFlushIntervalMs` | `UINT` |  | Maximum time data stays in buffers in ms |
| `p_nIsErrorCode` | `UDINT` |  | Errorcode write command |
| `p_rasCfgHeaderParamNames` | `REFERENCE TO ARRAY[1..20] OF T_MaxString` |  | Name of the parameter header names. Example 'Parameter1' |
| `p_sCfgDirectory` | `T_MaxString` |  | Name of the directory. Example 'C:\Log\' |
| `p_sCfgFileExtension` | `STRING(3)` |  | File name extension Example 'csv' |
| `p_sCfgFileName` | `T_MaxString` |  | Set the file name without extension and path |
| `p_sCfgSeparationChars` | `STRING(5)` |  | Separation chars between variables. Example ', ' |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
<details>
<summary><strong>FB_Init</strong> → BOOL</summary>

FB_Init is always available implicitly and it is used primarily for initialization.<br>The return value is not evaluated. For a specific influence, you can also declare the<br>methods explicitly and provide additional code there with the standard initialization<br>code. You can evaluate the return value.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `bInitRetains` | `BOOL` | INPUT | TRUE: the retain variables are initialized (reset warm / reset cold) |
| `bInCopyCode` | `BOOL` | INPUT | TRUE: the instance will be copied to the copy code afterward (online change) |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_AddParam</strong></summary>

Method to add parameters to logger.<br>Takes parameters name and value as input.<br>Returns TRUE when parameters is added.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sParamName` | `T_MaxString` | INPUT | Parameter name |
| `i_sValue` | `T_MaxString` | INPUT | Value |
</details>
<details>
<summary><strong>m_Finish</strong></summary>

Method to write the log string containing the header and possible parameters. <br>Takes the severity as input.<br>Returns TRUE if string is written to DB.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_eSeverity` | `E_LogSeverity` | INPUT | Severity |
</details>
<details>
<summary><strong>m_InitLog</strong></summary>

Method to add the header to the logger.<br>Takes as input the instance name, the method name, function name and a description.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sPosition` | `T_MaxString` | INPUT | Position |
| `i_sPouName` | `T_MaxString` | INPUT | POU name |
| `i_sInstance` | `T_MaxString` | INPUT | Instance |
| `i_sDescription` | `T_MaxString` | INPUT | Description |
</details>
<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
