
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Logging/FB_LoggerToRemote.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Logging/FB_LoggerToRemote.TcPOU)

# FB_LoggerToRemote (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Locals](#locals)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_LoggerToRemote {
        +m_AddParam()
        +m_Finish()
        +m_InitLog()
        +m_Main()
        +p_eSeverityLevel
        +p_nId
        +p_nIdReaded
        +p_sCfgSeparationChars
        +p_stLogData
        +p_sInstancePath : FB_Base
        +s_bAddSeperator : BOOL
        +s_astBuffer : ARRAY[0..99] OF ST_FB_LoggerToRemote
        +s_stLogInfo : ST_FB_LoggerToRemote
        +s_nReadIndex : UINT
        +s_nWriteIndex : UINT
        +s_nId : UDINT
        +s_sSeparationChars : STRING(5)
        +s_stLogData : ST_FB_LoggerToRemote
        +s_nIdReaded : UDINT
        +s_eSeverityLevel : E_LogSeverity
    }

    class FB_Base {
    }

    FB_LoggerToRemote --|> FB_Base : extends

    class ITF_FB_LogWriter {
        <<interface>>
    }

    FB_LoggerToRemote ..|> ITF_FB_LogWriter : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_AddParam | Method |  | FB_LoggerToRemote | Method to add parameters to logger. Takes parameters name and value as input. Returns TRUE when parameters is added. |
| m_Finish | Method |  | FB_LoggerToRemote | Method to write the log string containing the header and possible parameters.  Takes the severity as input. Returns TRUE if string is written to DB. |
| m_InitLog | Method |  | FB_LoggerToRemote | Method to add the header to the logger. Takes as input the instance name, the method name, function name and a description. |
| m_Main | Method |  | FB_LoggerToRemote | Main method of the FB |
| [p_eSeverityLevel](E_LogSeverity-%28DUT%29-GSBF_Common) | Property | E_LogSeverity | FB_LoggerToRemote | minimum Severity level to log |
| p_nId | Property | UDINT | FB_LoggerToRemote | Data readed by remote response |
| p_nIdReaded | Property | UDINT | FB_LoggerToRemote | Data readed by remote response |
| p_sCfgSeparationChars | Property | STRING(5) | FB_LoggerToRemote | Separation chars between variables. Example ', ' |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |
| [p_stLogData](ST_FB_LoggerToRemote-%28DUT%29-GSBF_Common) | Property | ST_FB_LoggerToRemote | FB_LoggerToRemote | Data that can be readed by remote |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GSBF_Common)



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_bAddSeperator` | `BOOL` | used for adding parameters to logstring |
| `s_astBuffer` | [ARRAY[0..99] OF ST_FB_LoggerToRemote](ST_FB_LoggerToRemote-%28DUT%29-GSBF_Common) |  |
| `s_stLogInfo` | [ST_FB_LoggerToRemote](ST_FB_LoggerToRemote-%28DUT%29-GSBF_Common) |  |
| `s_nReadIndex` | `UINT` |  |
| `s_nWriteIndex` | `UINT` |  |
| `s_nId` | `UDINT` |  |
| `s_sSeparationChars` | `STRING(5)` | Select '$t' for tab. |
| `s_stLogData` | [ST_FB_LoggerToRemote](ST_FB_LoggerToRemote-%28DUT%29-GSBF_Common) |  |
| `s_nIdReaded` | `UDINT` |  |
| `s_eSeverityLevel` | [E_LogSeverity](E_LogSeverity-%28DUT%29-GSBF_Common) |  |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_eSeverityLevel` | `E_LogSeverity` | FB_LoggerToRemote | minimum Severity level to log |
| `p_nId` | `UDINT` | FB_LoggerToRemote | Data readed by remote response |
| `p_nIdReaded` | `UDINT` | FB_LoggerToRemote | Data readed by remote response |
| `p_sCfgSeparationChars` | `STRING(5)` | FB_LoggerToRemote | Separation chars between variables. Example ', ' |
| `p_stLogData` | `ST_FB_LoggerToRemote` | FB_LoggerToRemote | Data that can be readed by remote |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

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
