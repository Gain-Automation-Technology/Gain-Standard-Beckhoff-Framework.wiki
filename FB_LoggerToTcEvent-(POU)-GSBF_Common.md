
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Logging/FB_LoggerToTcEvent.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Logging/FB_LoggerToTcEvent.TcPOU)


# FB_LoggerToTcEvent (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)

The FunctionBlock FB_LoggerToOutput is used to log messages/segments to the systems output.<br>The FB takes the separation characters as input.<br>This FB gives the possibility to create a string containing: instance name, method name, multiple parameters with values etc.<br>This string can then be written to the systems output.

## Class Diagram
```mermaid
classDiagram
    class FB_LoggerToTcEvent {
        +p_eSeverityLevel : E_LogSeverity
        +p_sCfgSeparationChars : STRING(5)
        +p_stDebugEventEntry : TcEventEntry
        +p_stErrorEventEntry : TcEventEntry
        +p_stFatalEventEntry : TcEventEntry
        +p_stInfoEventEntry : TcEventEntry
        +p_stTraceEventEntry : TcEventEntry
        +p_stWarningEventEntry : TcEventEntry
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_AddParam()
        +m_Finish()
        +m_InitLog()
        +m_Main()
    }

    class FB_Base {
    }

    FB_LoggerToTcEvent --|> FB_Base : extends

    class ITF_FB_LogWriter {
        <<interface>>
    }

    FB_LoggerToTcEvent ..|> ITF_FB_LogWriter : implements
```












## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_eSeverityLevel` | `E_LogSeverity` |  | minimum Severity level to log |
| `p_sCfgSeparationChars` | `STRING(5)` |  | Separation chars between variables. Example ', ' |
| `p_stDebugEventEntry` | `TcEventEntry` |  | Set Debug event entry |
| `p_stErrorEventEntry` | `TcEventEntry` |  | Set Error event entry |
| `p_stFatalEventEntry` | `TcEventEntry` |  | Set Fatal event entry |
| `p_stInfoEventEntry` | `TcEventEntry` |  | Set Info event entry |
| `p_stTraceEventEntry` | `TcEventEntry` |  | Set Trace event entry |
| `p_stWarningEventEntry` | `TcEventEntry` |  | Set Warning event entry |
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

Method to write the log string containing the header and possible parameters. <br>Takes the severity as input.<br>Returns TRUE if string is written to systems output.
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
