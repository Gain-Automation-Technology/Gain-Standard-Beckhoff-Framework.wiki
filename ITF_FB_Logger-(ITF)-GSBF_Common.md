[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Logging/_DUTs/ITF_FB_Logger.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/POUs/5_Auxiliary/Logging/_DUTs/ITF_FB_Logger.TcIO)


# ITF_FB_Logger (ITF)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class ITF_FB_Logger {
        <<interface>>
        +m_AddBoolParam() ITF_FB_Logger
        +m_AddIntParam() ITF_FB_Logger
        +m_AddLogger() BOOL
        +m_AddParam() ITF_FB_Logger
        +m_AddRealParam() ITF_FB_Logger
        +m_AddRealParamRound() ITF_FB_Logger
        +m_AddStringParam() ITF_FB_Logger
        +m_AddUIntParam() ITF_FB_Logger
        +m_AddWordParam() ITF_FB_Logger
        +m_Direct()
        +m_Finish()
        +m_FinishDebug()
        +m_FinishError()
        +m_FinishFatal()
        +m_FinishInfo()
        +m_FinishTrace()
        +m_FinishWarn()
        +m_InitLog() ITF_FB_Logger
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_FB_Logger:::interfaceClass
```

## Methods

<details>
<summary><strong>m_AddBoolParam</strong> → <a href="ITF_FB_Logger-%28ITF%29-GSBF_Common">ITF_FB_Logger</a></summary>

Method to add BOOL parameter to logger.
Takes parameter name and value as input.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sParamName` | `T_MaxString` | INPUT | Parameter name |
| `i_bValue` | `BOOL` | INPUT | force value |

#### Returns
**[ITF_FB_Logger](ITF_FB_Logger-%28ITF%29-GSBF_Common)**
</details>

<details>
<summary><strong>m_AddIntParam</strong> → <a href="ITF_FB_Logger-%28ITF%29-GSBF_Common">ITF_FB_Logger</a></summary>

Method to add INT parameter to logger.
Takes parameter name and value as input.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sParamName` | `T_MaxString` | INPUT | Parameter name |
| `i_nValue` | `LINT` | INPUT | Value |

#### Returns
**[ITF_FB_Logger](ITF_FB_Logger-%28ITF%29-GSBF_Common)**
</details>

<details>
<summary><strong>m_AddLogger</strong> → BOOL</summary>

Auto-generated description for AddLogger (returns BOOL).

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfLogger` | [ITF_FB_LogWriter](ITF_FB_LogWriter-%28ITF%29-GSBF_Common) | INPUT | Logger interface |

#### Returns
**BOOL** - s BOOL).
</details>

<details>
<summary><strong>m_AddParam</strong> → <a href="ITF_FB_Logger-%28ITF%29-GSBF_Common">ITF_FB_Logger</a></summary>

Method to add parameters to logger.
Takes parameters name and value as input.
Returns TRUE when parameters is added.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sParamName` | `T_MaxString` | INPUT | Parameter name |
| `i_Value` | `ANY` | INPUT | Value |

#### Returns
**[ITF_FB_Logger](ITF_FB_Logger-%28ITF%29-GSBF_Common)** - Method to add parameters to logger.
Takes parameters name and value as input.
Returns TRUE when parameters is added.
</details>

<details>
<summary><strong>m_AddRealParam</strong> → <a href="ITF_FB_Logger-%28ITF%29-GSBF_Common">ITF_FB_Logger</a></summary>

Method to add REAL parameter to logger.
Takes parameter name and value as input.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sParamName` | `T_MaxString` | INPUT | Parameter name |
| `i_fValue` | `LREAL` | INPUT | force value |

#### Returns
**[ITF_FB_Logger](ITF_FB_Logger-%28ITF%29-GSBF_Common)**
</details>

<details>
<summary><strong>m_AddRealParamRound</strong> → <a href="ITF_FB_Logger-%28ITF%29-GSBF_Common">ITF_FB_Logger</a></summary>

Method to add rounded REAL parameter to logger.
Takes parameter name, parameters value and number of decimals parameter has to be rounded to as input.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sParamName` | `T_MaxString` | INPUT | Parameter name |
| `i_fValue` | `LREAL` | INPUT | force value |
| `i_nNumerOfDecimals` | `INT` | INPUT | Numer of decimals |

#### Returns
**[ITF_FB_Logger](ITF_FB_Logger-%28ITF%29-GSBF_Common)**
</details>

<details>
<summary><strong>m_AddStringParam</strong> → <a href="ITF_FB_Logger-%28ITF%29-GSBF_Common">ITF_FB_Logger</a></summary>

Method to add STRING parameter to logger.
Takes parameter name and value as input.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sParamName` | `T_MaxString` | INPUT | Parameter name |
| `i_sValue` | `T_MaxString` | INPUT | Value |

#### Returns
**[ITF_FB_Logger](ITF_FB_Logger-%28ITF%29-GSBF_Common)**
</details>

<details>
<summary><strong>m_AddUIntParam</strong> → <a href="ITF_FB_Logger-%28ITF%29-GSBF_Common">ITF_FB_Logger</a></summary>

Method to add UINT parameter to logger.
Takes parameter name and value as input.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sParamName` | `T_MaxString` | INPUT | Parameter name |
| `i_nValue` | `ULINT` | INPUT | Value |

#### Returns
**[ITF_FB_Logger](ITF_FB_Logger-%28ITF%29-GSBF_Common)**
</details>

<details>
<summary><strong>m_AddWordParam</strong> → <a href="ITF_FB_Logger-%28ITF%29-GSBF_Common">ITF_FB_Logger</a></summary>

Method to add WORD parameter to logger.
Takes parameter name and value as input.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sParamName` | `T_MaxString` | INPUT | Parameter name |
| `i_nValue` | `LWORD` | INPUT | Value |

#### Returns
**[ITF_FB_Logger](ITF_FB_Logger-%28ITF%29-GSBF_Common)**
</details>

<details>
<summary><strong>m_Direct</strong></summary>

Method that logs the message directly, it only writes the header of the logger without parameters.
As input it takes the severity of the message, the instance name, the method name, function name and a description.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_eSeverity` | [E_LogSeverity](E_LogSeverity-%28DUT%29-GSBF_Common) | INPUT | Severity |
| `i_sPosition` | `T_MaxString` | INPUT | Position |
| `i_sPouName` | `T_MaxString` | INPUT | POU name |
| `i_sInstance` | `T_MaxString` | INPUT | Instance |
| `i_sDescription` | `T_MaxString` | INPUT | Description |

</details>

<details>
<summary><strong>m_Finish</strong></summary>

Method to write the log string containing the header and possible parameters. 
Takes the severity as input.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_eSeverity` | [E_LogSeverity](E_LogSeverity-%28DUT%29-GSBF_Common) | INPUT | Severity |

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

Method to add the header to the logger.
Takes as input the instance name, the method name, function name and a description.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sPosition` | `T_MaxString` | INPUT | Position |
| `i_sPouName` | `T_MaxString` | INPUT | POU name |
| `i_sInstance` | `T_MaxString` | INPUT | Instance |
| `i_sDescription` | `T_MaxString` | INPUT | Description |

#### Returns
**[ITF_FB_Logger](ITF_FB_Logger-%28ITF%29-GSBF_Common)**
</details>

