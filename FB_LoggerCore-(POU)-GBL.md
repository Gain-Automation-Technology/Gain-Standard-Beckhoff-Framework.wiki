

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# FB_LoggerCore (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Logging/FB_LoggerCore.TcPOU](GBL/POUs/5_Auxiliary/Logging/FB_LoggerCore.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Methods](#methods)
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


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_LoggerCore | m_AddBoolParam | Method | Method to add BOOL parameter to logger. Takes parameter name and value as input. |
| FB_LoggerCore | m_AddIntParam | Method | Method to add INT parameter to logger. Takes parameter name and value as input. |
| FB_LoggerCore | m_AddLogger | Method | Add logger |
| FB_LoggerCore | m_AddParam | Method | Method to add parameters to logger. Takes parameters name and value as input. Returns TRUE when parameters is added. |
| FB_LoggerCore | m_AddRealParam | Method | Method to add REAL parameter to logger. Takes parameter name and value as input. |
| FB_LoggerCore | m_AddRealParamRound | Method | Method to add rounded REAL parameter to logger. Takes parameter name, parameters value and number of decimals parameter has to be rounded to as input. |
| FB_LoggerCore | m_AddStringParam | Method | Method to add STRING parameter to logger. Takes parameter name and value as input. |
| FB_LoggerCore | m_AddUIntParam | Method | Method to add UINT parameter to logger. Takes parameter name and value as input. |
| FB_LoggerCore | m_AddWordParam | Method | Method to add WORD parameter to logger. Takes parameter name and value as input. |
| FB_LoggerCore | m_Direct | Method | Method that logs the message directly, it only writes the header of the logger without parameters. As input it takes the severity of the message, the instance name, the method name, function name and a description. |
| FB_LoggerCore | m_Finish | Method | Method to write the log string containing the header and possible parameters.  Takes the severity as input. |
| FB_LoggerCore | m_FinishDebug | Method | Method to write the log string containing the header and possible parameters. |
| FB_LoggerCore | m_FinishError | Method | Method to write the log string containing the header and possible parameters. |
| FB_LoggerCore | m_FinishFatal | Method | Method to write the log string containing the header and possible parameters. |
| FB_LoggerCore | m_FinishInfo | Method | Method to write the log string containing the header and possible parameters. |
| FB_LoggerCore | m_FinishTrace | Method | Method to write the log string containing the header and possible parameters. |
| FB_LoggerCore | m_FinishWarn | Method | Method to write the log string containing the header and possible parameters. |
| FB_LoggerCore | m_InitLog | Method | Method to add the header to the logger. Takes as input the instance name, the method name, function name and a description. |
| FB_LoggerCore | m_Main | Method | Main method of the FB. |
| FB_LoggerCore | p_eSeverityLevel | Property |  |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)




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
