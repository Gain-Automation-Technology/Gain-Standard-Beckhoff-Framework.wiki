
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Logging/FB_LoggerCore.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Logging/FB_LoggerCore.TcPOU)

# FB_LoggerCore (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Locals](#locals)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_LoggerCore {
        +m_AddBoolParam()
        +m_AddIntParam()
        +m_AddLogger()
        +m_AddParam()
        +m_AddRealParam()
        +m_AddRealParamRound()
        +m_AddStringParam()
        +m_AddUIntParam()
        +m_AddWordParam()
        +m_Direct()
        +m_Finish()
        +m_FinishDebug()
        +m_FinishError()
        +m_FinishFatal()
        +m_FinishInfo()
        +m_FinishTrace()
        +m_FinishWarn()
        +m_InitLog()
        +m_Main()
        +p_eSeverityLevel
        +p_sInstancePath : FB_Base
        +s_nMAXLOGGERS : UINT
        +s_aitfLoggers : ARRAY[0..s_nMAXLOGGERS] OF ITF_FB_LogWriter
        +s_nLoggers : UINT
        +s_eSeverityLevel : E_LogSeverity
    }

    class FB_Base {
    }

    FB_LoggerCore --|> FB_Base : extends

    class ITF_FB_Logger {
        <<interface>>
    }

    FB_LoggerCore ..|> ITF_FB_Logger : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_AddBoolParam | Method |  | FB_LoggerCore | Method to add BOOL parameter to logger. Takes parameter name and value as input. |
| m_AddIntParam | Method |  | FB_LoggerCore | Method to add INT parameter to logger. Takes parameter name and value as input. |
| m_AddLogger | Method | BOOL | FB_LoggerCore | Add logger |
| m_AddParam | Method |  | FB_LoggerCore | Method to add parameters to logger. Takes parameters name and value as input. Returns TRUE when parameters is added. |
| m_AddRealParam | Method |  | FB_LoggerCore | Method to add REAL parameter to logger. Takes parameter name and value as input. |
| m_AddRealParamRound | Method |  | FB_LoggerCore | Method to add rounded REAL parameter to logger. Takes parameter name, parameters value and number of decimals parameter has to be rounded to as input. |
| m_AddStringParam | Method |  | FB_LoggerCore | Method to add STRING parameter to logger. Takes parameter name and value as input. |
| m_AddUIntParam | Method |  | FB_LoggerCore | Method to add UINT parameter to logger. Takes parameter name and value as input. |
| m_AddWordParam | Method |  | FB_LoggerCore | Method to add WORD parameter to logger. Takes parameter name and value as input. |
| m_Direct | Method |  | FB_LoggerCore | Method that logs the message directly, it only writes the header of the logger without parameters. As input it takes the severity of the message, the instance name, the method name, function name and a description. |
| m_Finish | Method |  | FB_LoggerCore | Method to write the log string containing the header and possible parameters.  Takes the severity as input. |
| m_FinishDebug | Method |  | FB_LoggerCore | Method to write the log string containing the header and possible parameters. |
| m_FinishError | Method |  | FB_LoggerCore | Method to write the log string containing the header and possible parameters. |
| m_FinishFatal | Method |  | FB_LoggerCore | Method to write the log string containing the header and possible parameters. |
| m_FinishInfo | Method |  | FB_LoggerCore | Method to write the log string containing the header and possible parameters. |
| m_FinishTrace | Method |  | FB_LoggerCore | Method to write the log string containing the header and possible parameters. |
| m_FinishWarn | Method |  | FB_LoggerCore | Method to write the log string containing the header and possible parameters. |
| m_InitLog | Method |  | FB_LoggerCore | Method to add the header to the logger. Takes as input the instance name, the method name, function name and a description. |
| m_Main | Method |  | FB_LoggerCore | Main method of the FB. |
| [p_eSeverityLevel](E_LogSeverity-%28DUT%29-GSBF_Common) | Property | E_LogSeverity | FB_LoggerCore | minimum Severity level to log |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GSBF_Common)



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_nMAXLOGGERS` | `UINT` |  |
| `s_aitfLoggers` | [ARRAY[0..s_nMAXLOGGERS] OF ITF_FB_LogWriter](ITF_FB_LogWriter-%28ITF%29-GSBF_Common) |  |
| `s_nLoggers` | `UINT` |  |
| `s_eSeverityLevel` | [E_LogSeverity](E_LogSeverity-%28DUT%29-GSBF_Common) | Property variables -  You must not read or write these directly, use the property!!! |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_eSeverityLevel` | `E_LogSeverity` | FB_LoggerCore | minimum Severity level to log |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods

<details>
<summary><strong>m_AddBoolParam</strong></summary>

Method to add BOOL parameter to logger.
Takes parameter name and value as input.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sParamName` | `T_MaxString` | INPUT |  |
| `i_bValue` | `BOOL` | INPUT |  |
</details>
<details>
<summary><strong>m_AddIntParam</strong></summary>

Method to add INT parameter to logger.
Takes parameter name and value as input.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sParamName` | `T_MaxString` | INPUT |  |
| `i_nValue` | `LINT` | INPUT |  |
</details>
<details>
<summary><strong>m_AddLogger</strong> → BOOL</summary>

Add logger
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfLogger` | `ITF_FB_LogWriter` | INPUT |  |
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
| `i_Value` | `ANY` | INPUT |  |
</details>
<details>
<summary><strong>m_AddRealParam</strong></summary>

Method to add REAL parameter to logger.
Takes parameter name and value as input.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sParamName` | `T_MaxString` | INPUT |  |
| `i_fValue` | `LREAL` | INPUT |  |
</details>
<details>
<summary><strong>m_AddRealParamRound</strong></summary>

Method to add rounded REAL parameter to logger.
Takes parameter name, parameters value and number of decimals parameter has to be rounded to as input.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sParamName` | `T_MaxString` | INPUT |  |
| `i_fValue` | `LREAL` | INPUT |  |
| `i_nNumerOfDecimals` | `INT` | INPUT |  |
</details>
<details>
<summary><strong>m_AddStringParam</strong></summary>

Method to add STRING parameter to logger.
Takes parameter name and value as input.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sParamName` | `T_MaxString` | INPUT |  |
| `i_sValue` | `T_MaxString` | INPUT |  |
</details>
<details>
<summary><strong>m_AddUIntParam</strong></summary>

Method to add UINT parameter to logger.
Takes parameter name and value as input.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sParamName` | `T_MaxString` | INPUT |  |
| `i_nValue` | `ULINT` | INPUT |  |
</details>
<details>
<summary><strong>m_AddWordParam</strong></summary>

Method to add WORD parameter to logger.
Takes parameter name and value as input.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sParamName` | `T_MaxString` | INPUT |  |
| `i_nValue` | `LWORD` | INPUT |  |
</details>
<details>
<summary><strong>m_Direct</strong></summary>

Method that logs the message directly, it only writes the header of the logger without parameters.
As input it takes the severity of the message, the instance name, the method name, function name and a description.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_eSeverity` | `E_LogSeverity` | INPUT |  |
| `i_sPosition` | `T_MaxString` | INPUT |  |
| `i_sPouName` | `T_MaxString` | INPUT |  |
| `i_sInstance` | `T_MaxString` | INPUT |  |
| `i_sDescription` | `T_MaxString` | INPUT |  |
</details>
<details>
<summary><strong>m_Finish</strong></summary>

Method to write the log string containing the header and possible parameters. 
Takes the severity as input.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_eSeverity` | `E_LogSeverity` | INPUT |  |
</details>
<details>
<summary><strong>m_FinishDebug</strong></summary>

Method to write the log string containing the header and possible parameters.
</details>
<details>
<summary><strong>m_FinishError</strong></summary>

Method to write the log string containing the header and possible parameters.
</details>
<details>
<summary><strong>m_FinishFatal</strong></summary>

Method to write the log string containing the header and possible parameters.
</details>
<details>
<summary><strong>m_FinishInfo</strong></summary>

Method to write the log string containing the header and possible parameters.
</details>
<details>
<summary><strong>m_FinishTrace</strong></summary>

Method to write the log string containing the header and possible parameters.
</details>
<details>
<summary><strong>m_FinishWarn</strong></summary>

Method to write the log string containing the header and possible parameters.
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

Main method of the FB.
</details>
