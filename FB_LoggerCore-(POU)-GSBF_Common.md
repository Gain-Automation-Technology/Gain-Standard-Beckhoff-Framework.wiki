
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Logging/FB_LoggerCore.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Logging/FB_LoggerCore.TcPOU)


# FB_LoggerCore (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [InOuts](#inouts)
- [Properties](#properties)
- [Methods](#methods)

The FunctionBlock FB_Logger is used to log messages/segments to Databases, files or the systems output.
The FB takes the type the messages/segments has to be logged to, the severity level, filename, 
file extension, directory, separation characters and the max buffer interval as input.
As output this FB gives back the error code.
This FB gives the possibility to create a string containing: instance name, method name, multiple parameters with values etc.
This string can then be written to a DB, file or the systems output.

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
    }

    class FB_Base {
    }

    FB_LoggerCore --|> FB_Base : extends

    class ITF_FB_Logger {
        <<interface>>
    }

    FB_LoggerCore ..|> ITF_FB_Logger : implements
```









































## Inputs
| Method | Name | Type | Description |
| ------ | ---- | ---- | ----------- |
| `m_AddBoolParam` | `i_sParamName` | `T_MaxString` |  |
| `m_AddBoolParam` | `i_bValue` | `BOOL` |  |
| `m_AddIntParam` | `i_sParamName` | `T_MaxString` |  |
| `m_AddIntParam` | `i_nValue` | `LINT` |  |
| `m_AddLogger` | `i_itfLogger` | `ITF_FB_LogWriter` |  |
| `m_AddParam` | `i_sParamName` | `T_MaxString` |  |
| `m_AddParam` | `i_Value` | `ANY` |  |
| `m_AddRealParam` | `i_sParamName` | `T_MaxString` |  |
| `m_AddRealParam` | `i_fValue` | `LREAL` |  |
| `m_AddRealParamRound` | `i_sParamName` | `T_MaxString` |  |
| `m_AddRealParamRound` | `i_fValue` | `LREAL` |  |
| `m_AddRealParamRound` | `i_nNumerOfDecimals` | `INT` |  |
| `m_AddStringParam` | `i_sParamName` | `T_MaxString` |  |
| `m_AddStringParam` | `i_sValue` | `T_MaxString` |  |
| `m_AddUIntParam` | `i_sParamName` | `T_MaxString` |  |
| `m_AddUIntParam` | `i_nValue` | `ULINT` |  |
| `m_AddWordParam` | `i_sParamName` | `T_MaxString` |  |
| `m_AddWordParam` | `i_nValue` | `LWORD` |  |
| `m_Direct` | `i_eSeverity` | `E_LogSeverity` |  |
| `m_Direct` | `i_sPosition` | `T_MaxString` |  |
| `m_Direct` | `i_sPouName` | `T_MaxString` |  |
| `m_Direct` | `i_sInstance` | `T_MaxString` |  |
| `m_Direct` | `i_sDescription` | `T_MaxString` |  |
| `m_Finish` | `i_eSeverity` | `E_LogSeverity` |  |
| `m_InitLog` | `i_sPosition` | `T_MaxString` |  |
| `m_InitLog` | `i_sPouName` | `T_MaxString` |  |
| `m_InitLog` | `i_sInstance` | `T_MaxString` |  |
| `m_InitLog` | `i_sDescription` | `T_MaxString` |  |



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
