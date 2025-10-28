

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# FB_LoggerToTcEvent (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Logging/FB_LoggerToTcEvent.TcPOU](GBL/POUs/5_Auxiliary/Logging/FB_LoggerToTcEvent.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_LoggerToTcEvent {
        +m_AddParam()
        +m_Finish()
        +m_InitLog()
        +m_Main()
        +p_eSeverityLevel
        +p_sCfgSeperationChars
        +p_stDebugEventEntry
        +p_stErrorEventEntry
        +p_stFatalEventEntry
        +p_stInfoEventEntry
        +p_stTraceEventEntry
        +p_stWarningEventEntry
        +p_sInstancePath : FB_Base
    }

    class FB_Base {
    }

    FB_LoggerToTcEvent --|> FB_Base : extends

    class ITF_FB_LogWriter {
        <<interface>>
    }

    FB_LoggerToTcEvent ..|> ITF_FB_LogWriter : implements
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_LoggerToTcEvent | m_AddParam | Method | Method to add parameters to logger. Takes parameters name and value as input. Returns TRUE when parameters is added. |
| FB_LoggerToTcEvent | m_Finish | Method | Method to write the log string containing the header and possible parameters.  Takes the severity as input. Returns TRUE if string is written to systems output. |
| FB_LoggerToTcEvent | m_InitLog | Method | Method to add the header to the logger. Takes as input the instance name, the method name, function name and a description. |
| FB_LoggerToTcEvent | m_Main | Method | Main method of the FB |
| FB_LoggerToTcEvent | p_eSeverityLevel | Property |  |
| FB_LoggerToTcEvent | p_sCfgSeperationChars | Property |  |
| FB_LoggerToTcEvent | p_stDebugEventEntry | Property |  |
| FB_LoggerToTcEvent | p_stErrorEventEntry | Property |  |
| FB_LoggerToTcEvent | p_stFatalEventEntry | Property |  |
| FB_LoggerToTcEvent | p_stInfoEventEntry | Property |  |
| FB_LoggerToTcEvent | p_stTraceEventEntry | Property |  |
| FB_LoggerToTcEvent | p_stWarningEventEntry | Property |  |
| FB_Base | p_sInstancePath | Property |  |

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
Returns TRUE if string is written to systems output.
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
