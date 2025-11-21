
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Logging/FB_LoggerToFile.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Logging/FB_LoggerToFile.TcPOU)


# FB_LoggerToFile (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [InOuts](#inouts)
- [Properties](#properties)
- [Methods](#methods)

The FunctionBlock FB_LoggerToFile is used to log messages/segments to files.
The FB takes the filename, file extension, directory, the header, separation characters and the max buffer interval as input.
As output this FB gives back the error code.
This FB gives the possibility to create a string containing: instance name, method name, multiple parameters with values etc.
This string can then be written to a file.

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
        +p_sCfgSeparationChars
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













## Inputs
| Method | Name | Type | Description |
| ------ | ---- | ---- | ----------- |
| `FB_Init` | `bInitRetains` | `BOOL` |  |
| `FB_Init` | `bInCopyCode` | `BOOL` |  |
| `m_AddParam` | `i_sParamName` | `T_MaxString` |  |
| `m_AddParam` | `i_sValue` | `T_MaxString` |  |
| `m_Finish` | `i_eSeverity` | `E_LogSeverity` |  |
| `m_InitLog` | `i_sPosition` | `T_MaxString` |  |
| `m_InitLog` | `i_sPouName` | `T_MaxString` |  |
| `m_InitLog` | `i_sInstance` | `T_MaxString` |  |
| `m_InitLog` | `i_sDescription` | `T_MaxString` |  |



## Properties
| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bCfgAddColumn_Instance` | `BOOL` | FB_LoggerToFile | Configuration: Add column to logfile |
| `p_bCfgAddColumn_Position` | `BOOL` | FB_LoggerToFile | Configuration: Add column to logfile |
| `p_bCfgAddColumn_PouName` | `BOOL` | FB_LoggerToFile | Configuration: Add column to logfile |
| `p_eCfgFileInterval` | `E_LogToFile_FileInterval` | FB_LoggerToFile | Interval on which a new file is created |
| `p_eSeverityLevel` | `E_LogSeverity` | FB_LoggerToFile | minimum Severity level to log |
| `p_nCfgFileLifeTime` | `UDINT` | FB_LoggerToFile | File life time in days, when a file lifes after the file-life-time then it is deleted. 0 = Do not delete files |
| `p_nCfgMaxBufferFlushIntervalMs` | `UINT` | FB_LoggerToFile | Maximum time data stays in buffers in ms |
| `p_nIsErrorCode` | `UDINT` | FB_LoggerToFile | Errorcode write command |
| `p_rasCfgHeaderParamNames` | `REFERENCE TO ARRAY[1..20] OF T_MaxString` | FB_LoggerToFile | Name of the parameter header names. Example 'Parameter1' |
| `p_sCfgDirectory` | `T_MaxString` | FB_LoggerToFile | Name of the directory. Example 'C:\Log\' |
| `p_sCfgFileExtension` | `STRING(3)` | FB_LoggerToFile | File name extension Example 'csv' |
| `p_sCfgFileName` | `T_MaxString` | FB_LoggerToFile | Set the file name without extension and path |
| `p_sCfgSeparationChars` | `STRING(5)` | FB_LoggerToFile | Separation chars between variables. Example ', ' |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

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
