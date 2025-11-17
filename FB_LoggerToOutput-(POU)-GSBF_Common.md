
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Logging/FB_LoggerToOutput.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Logging/FB_LoggerToOutput.TcPOU)

# FB_LoggerToOutput (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Locals](#locals)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_LoggerToOutput {
        +m_AddParam()
        +m_Finish()
        +m_InitLog()
        +m_Main()
        +p_eSeverityLevel
        +p_sCfgSeparationChars
        +p_sInstancePath : FB_Base
        +s_sLogString : STRING(500)
        +s_bAddSeperator : BOOL
        +s_sSeparationChars : STRING(5)
        +s_eSeverityLevel : E_LogSeverity
    }

    class FB_Base {
    }

    FB_LoggerToOutput --|> FB_Base : extends

    class ITF_FB_LogWriter {
        <<interface>>
    }

    FB_LoggerToOutput ..|> ITF_FB_LogWriter : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_AddParam | Method |  | FB_LoggerToOutput | Method to add parameters to logger. Takes parameters name and value as input. Returns TRUE when parameters is added. |
| m_Finish | Method |  | FB_LoggerToOutput | Method to write the log string containing the header and possible parameters.  Takes the severity as input. Returns TRUE if string is written to systems output. |
| m_InitLog | Method |  | FB_LoggerToOutput | Method to add the header to the logger. Takes as input the instance name, the method name, function name and a description. |
| m_Main | Method |  | FB_LoggerToOutput | Main method of the FB |
| [p_eSeverityLevel](E_LogSeverity-%28DUT%29-GSBF_Common) | Property | E_LogSeverity | FB_LoggerToOutput | minimum Severity level to log |
| p_sCfgSeparationChars | Property | STRING(5) | FB_LoggerToOutput | Separation chars between variables. Example ', ' |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GSBF_Common)



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_sLogString` | `STRING(500)` |  |
| `s_bAddSeperator` | `BOOL` |  |
| `s_sSeparationChars` | `STRING(5)` | Select '$t' for tab. |
| `s_eSeverityLevel` | [E_LogSeverity](E_LogSeverity-%28DUT%29-GSBF_Common) |  |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_eSeverityLevel` | `E_LogSeverity` | FB_LoggerToOutput | minimum Severity level to log |
| `p_sCfgSeparationChars` | `STRING(5)` | FB_LoggerToOutput | Separation chars between variables. Example ', ' |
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
