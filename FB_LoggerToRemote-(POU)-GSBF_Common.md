
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Logging/FB_LoggerToRemote.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Logging/FB_LoggerToRemote.TcPOU)


# FB_LoggerToRemote (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)

The FunctionBlock FB_LoggerToDB is used to log messages/segments to Databases.<br>The FB takes the max buffer interval after which the buffer is flusehd to file as input.<br>This FB gives the possibility to create a string containing: instance name, method name, multiple parameters with values etc.<br>This string can then be written to a DB.

## Class Diagram
```mermaid
classDiagram
    class FB_LoggerToRemote {
        +p_eSeverityLevel : E_LogSeverity
        +p_nId : UDINT
        +p_nIdReaded : UDINT
        +p_sCfgSeparationChars : STRING(5)
        +p_stLogData : ST_FB_LoggerToRemote
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_AddParam()
        +m_Finish()
        +m_InitLog()
        +m_Main()
    }

    class FB_Base {
    }

    FB_LoggerToRemote --|> FB_Base : extends

    class ITF_FB_LogWriter {
        <<interface>>
    }

    FB_LoggerToRemote ..|> ITF_FB_LogWriter : implements
```












## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_eSeverityLevel` | `E_LogSeverity` |  | minimum Severity level to log |
| `p_nId` | `UDINT` |  | Data readed by remote response |
| `p_nIdReaded` | `UDINT` |  | Data readed by remote response |
| `p_sCfgSeparationChars` | `STRING(5)` |  | Separation chars between variables. Example ', ' |
| `p_stLogData` | `ST_FB_LoggerToRemote` |  | Data that can be readed by remote |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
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
