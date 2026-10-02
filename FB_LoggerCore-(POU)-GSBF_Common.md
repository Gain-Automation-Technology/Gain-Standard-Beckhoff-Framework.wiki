[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Logging/FB_LoggerCore.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/POUs/5_Auxiliary/Logging/FB_LoggerCore.TcPOU)


# FB_LoggerCore (FUNCTION_BLOCK)



## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)

The FunctionBlock FB_Logger is used to log messages/segments to Databases, files or the systems output.<br>The FB takes the type the messages/segments has to be logged to, the severity level, filename, <br>file extension, directory, separation characters and the max buffer interval as input.<br>As output this FB gives back the error code.<br>This FB gives the possibility to create a string containing: instance name, method name, multiple parameters with values etc.<br>This string can then be written to a DB, file or the systems output.

## Class Diagram
```mermaid
classDiagram
    class FB_LoggerCore {
        +p_eSeverityLevel : E_LogSeverity
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_AddBoolParam() : ITF_FB_Logger
        +m_AddIntParam() : ITF_FB_Logger
        +m_AddLogger() : BOOL
        +m_AddParam() : ITF_FB_Logger
        +m_AddRealParam() : ITF_FB_Logger
        +m_AddRealParamRound() : ITF_FB_Logger
        +m_AddStringParam() : ITF_FB_Logger
        +m_AddUIntParam() : ITF_FB_Logger
        +m_AddWordParam() : ITF_FB_Logger
        +m_Direct()
        +m_Finish()
        +m_FinishDebug()
        +m_FinishError()
        +m_FinishFatal()
        +m_FinishInfo()
        +m_FinishTrace()
        +m_FinishWarn()
        +m_InitLog() : ITF_FB_Logger
        +m_Main()
    }

    class FB_Base {
    }

    FB_LoggerCore --|> FB_Base : extends

    class ITF_FB_Logger {
        <<interface>>
    }

    FB_LoggerCore ..|> ITF_FB_Logger : implements
```












## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_eSeverityLevel` | `E_LogSeverity` |  | minimum Severity level to log |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
<details>
<summary><strong>m_AddBoolParam</strong> → <a href="ITF_FB_Logger-%28ITF%29-GSBF_Common">ITF_FB_Logger</a></summary>

Method to add BOOL parameter to logger.<br>Takes parameter name and value as input.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sParamName` | `T_MaxString` | INPUT | Parameter name |
| `i_bValue` | `BOOL` | INPUT | force value |
#### Returns
**ITF_FB_Logger**
</details>
<details>
<summary><strong>m_AddIntParam</strong> → <a href="ITF_FB_Logger-%28ITF%29-GSBF_Common">ITF_FB_Logger</a></summary>

Method to add INT parameter to logger.<br>Takes parameter name and value as input.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sParamName` | `T_MaxString` | INPUT | Parameter name |
| `i_nValue` | `LINT` | INPUT | Value |
#### Returns
**ITF_FB_Logger**
</details>
<details>
<summary><strong>m_AddLogger</strong> → BOOL</summary>

Auto-generated description for AddLogger (returns BOOL).
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfLogger` | `ITF_FB_LogWriter` | INPUT | Logger interface |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_AddParam</strong> → <a href="ITF_FB_Logger-%28ITF%29-GSBF_Common">ITF_FB_Logger</a></summary>

Method to add parameters to logger.<br>Takes parameters name and value as input.<br>Returns TRUE when parameters is added.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sParamName` | `T_MaxString` | INPUT | Parameter name |
| `i_Value` | `ANY` | INPUT | Value |
#### Returns
**ITF_FB_Logger**
</details>
<details>
<summary><strong>m_AddRealParam</strong> → <a href="ITF_FB_Logger-%28ITF%29-GSBF_Common">ITF_FB_Logger</a></summary>

Method to add REAL parameter to logger.<br>Takes parameter name and value as input.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sParamName` | `T_MaxString` | INPUT | Parameter name |
| `i_fValue` | `LREAL` | INPUT | force value |
#### Returns
**ITF_FB_Logger**
</details>
<details>
<summary><strong>m_AddRealParamRound</strong> → <a href="ITF_FB_Logger-%28ITF%29-GSBF_Common">ITF_FB_Logger</a></summary>

Method to add rounded REAL parameter to logger.<br>Takes parameter name, parameters value and number of decimals parameter has to be rounded to as input.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sParamName` | `T_MaxString` | INPUT | Parameter name |
| `i_fValue` | `LREAL` | INPUT | force value |
| `i_nNumerOfDecimals` | `INT` | INPUT | Numer of decimals |
#### Returns
**ITF_FB_Logger**
</details>
<details>
<summary><strong>m_AddStringParam</strong> → <a href="ITF_FB_Logger-%28ITF%29-GSBF_Common">ITF_FB_Logger</a></summary>

Method to add STRING parameter to logger.<br>Takes parameter name and value as input.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sParamName` | `T_MaxString` | INPUT | Parameter name |
| `i_sValue` | `T_MaxString` | INPUT | Value |
#### Returns
**ITF_FB_Logger**
</details>
<details>
<summary><strong>m_AddUIntParam</strong> → <a href="ITF_FB_Logger-%28ITF%29-GSBF_Common">ITF_FB_Logger</a></summary>

Method to add UINT parameter to logger.<br>Takes parameter name and value as input.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sParamName` | `T_MaxString` | INPUT | Parameter name |
| `i_nValue` | `ULINT` | INPUT | Value |
#### Returns
**ITF_FB_Logger**
</details>
<details>
<summary><strong>m_AddWordParam</strong> → <a href="ITF_FB_Logger-%28ITF%29-GSBF_Common">ITF_FB_Logger</a></summary>

Method to add WORD parameter to logger.<br>Takes parameter name and value as input.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sParamName` | `T_MaxString` | INPUT | Parameter name |
| `i_nValue` | `LWORD` | INPUT | Value |
#### Returns
**ITF_FB_Logger**
</details>
<details>
<summary><strong>m_Direct</strong></summary>

Method that logs the message directly, it only writes the header of the logger without parameters.<br>As input it takes the severity of the message, the instance name, the method name, function name and a description.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_eSeverity` | `E_LogSeverity` | INPUT | Severity |
| `i_sPosition` | `T_MaxString` | INPUT | Position |
| `i_sPouName` | `T_MaxString` | INPUT | POU name |
| `i_sInstance` | `T_MaxString` | INPUT | Instance |
| `i_sDescription` | `T_MaxString` | INPUT | Description |
</details>
<details>
<summary><strong>m_Finish</strong></summary>

Method to write the log string containing the header and possible parameters. <br>Takes the severity as input.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_eSeverity` | `E_LogSeverity` | INPUT | Severity |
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
<summary><strong>m_InitLog</strong> → <a href="ITF_FB_Logger-%28ITF%29-GSBF_Common">ITF_FB_Logger</a></summary>

Method to add the header to the logger.<br>Takes as input the instance name, the method name, function name and a description.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sPosition` | `T_MaxString` | INPUT | Position |
| `i_sPouName` | `T_MaxString` | INPUT | POU name |
| `i_sInstance` | `T_MaxString` | INPUT | Instance |
| `i_sDescription` | `T_MaxString` | INPUT | Description |
#### Returns
**ITF_FB_Logger**
</details>
<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB.
</details>
