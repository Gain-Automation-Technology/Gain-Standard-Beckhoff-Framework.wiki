
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Logging/FB_LoggerToRemote.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Logging/FB_LoggerToRemote.TcPOU)

# FB_LoggerToRemote (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Methods](#methods)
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
        +p_sCfgSeperationChars
        +p_stLogData
        +p_sInstancePath : FB_Base
        +s_bAddSeperator : BOOL
        +s_astBuffer : ARRAY[0..99] OF ST_FB_LoggerToRemote
        +s_stLogInfo : ST_FB_LoggerToRemote
        +s_nReadIndex : UINT
        +s_nWriteIndex : UINT
        +s_nId : UDINT
        +s_sSeperationChars : STRING(5)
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
| [p_eSeverityLevel](E_LogSeverity-%28DUT%29-GBL) | Property | E_LogSeverity | FB_LoggerToRemote | minimum Severity level to log |
| p_nId | Property | UDINT | FB_LoggerToRemote | Data readed by remote response |
| p_nIdReaded | Property | UDINT | FB_LoggerToRemote | Data readed by remote response |
| p_sCfgSeperationChars | Property | STRING(5) | FB_LoggerToRemote | Seperation chars between variables. Example ', ' |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GBL) |  |
| [p_stLogData](ST_FB_LoggerToRemote-%28DUT%29-GBL) | Property | ST_FB_LoggerToRemote | FB_LoggerToRemote | Data that can be readed by remote |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)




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
