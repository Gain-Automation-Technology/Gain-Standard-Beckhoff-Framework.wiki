
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_FB_Logger (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Logging/_DUTs/ITF_FB_Logger.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Logging/_DUTs/ITF_FB_Logger.TcIO)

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
<summary><strong>m_AddBoolParam</strong> → <a href="GSBF_Common/POUs/5_Auxiliary/Logging/_DUTs/ITF_FB_Logger">ITF_FB_Logger</a></summary>

Auto-generated description for AddBoolParam (returns ITF_FB_Logger).

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sParamName` | `T_MaxString` | INPUT |  |
| `i_bValue` | `BOOL` | INPUT |  |

#### Returns
**[ITF_FB_Logger](GSBF_Common/POUs/5_Auxiliary/Logging/_DUTs/ITF_FB_Logger)** - s ITF_FB_Logger).
</details>

<details>
<summary><strong>m_AddIntParam</strong> → <a href="GSBF_Common/POUs/5_Auxiliary/Logging/_DUTs/ITF_FB_Logger">ITF_FB_Logger</a></summary>

Auto-generated description for AddIntParam (returns ITF_FB_Logger).

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sParamName` | `T_MaxString` | INPUT |  |
| `i_nValue` | `LINT` | INPUT |  |

#### Returns
**[ITF_FB_Logger](GSBF_Common/POUs/5_Auxiliary/Logging/_DUTs/ITF_FB_Logger)** - s ITF_FB_Logger).
</details>

<details>
<summary><strong>m_AddLogger</strong> → BOOL</summary>

Auto-generated description for AddLogger (returns BOOL).

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfLogger` | [ITF_FB_LogWriter](GSBF_Common/POUs/5_Auxiliary/Logging/_DUTs/ITF_FB_LogWriter) | INPUT |  |

#### Returns
**BOOL** - s BOOL).
</details>

<details>
<summary><strong>m_AddParam</strong> → <a href="GSBF_Common/POUs/5_Auxiliary/Logging/_DUTs/ITF_FB_Logger">ITF_FB_Logger</a></summary>

Auto-generated description for AddParam (returns ITF_FB_Logger).

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sParamName` | `T_MaxString` | INPUT |  |
| `i_Value` | `ANY` | INPUT |  |

#### Returns
**[ITF_FB_Logger](GSBF_Common/POUs/5_Auxiliary/Logging/_DUTs/ITF_FB_Logger)** - s ITF_FB_Logger).
</details>

<details>
<summary><strong>m_AddRealParam</strong> → <a href="GSBF_Common/POUs/5_Auxiliary/Logging/_DUTs/ITF_FB_Logger">ITF_FB_Logger</a></summary>

Auto-generated description for AddRealParam (returns ITF_FB_Logger).

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sParamName` | `T_MaxString` | INPUT |  |
| `i_fValue` | `LREAL` | INPUT |  |

#### Returns
**[ITF_FB_Logger](GSBF_Common/POUs/5_Auxiliary/Logging/_DUTs/ITF_FB_Logger)** - s ITF_FB_Logger).
</details>

<details>
<summary><strong>m_AddRealParamRound</strong> → <a href="GSBF_Common/POUs/5_Auxiliary/Logging/_DUTs/ITF_FB_Logger">ITF_FB_Logger</a></summary>

Auto-generated description for AddRealParamRound (returns ITF_FB_Logger).

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sParamName` | `T_MaxString` | INPUT |  |
| `i_fValue` | `LREAL` | INPUT |  |
| `i_nNumerOfDecimals` | `INT` | INPUT |  |

#### Returns
**[ITF_FB_Logger](GSBF_Common/POUs/5_Auxiliary/Logging/_DUTs/ITF_FB_Logger)** - s ITF_FB_Logger).
</details>

<details>
<summary><strong>m_AddStringParam</strong> → <a href="GSBF_Common/POUs/5_Auxiliary/Logging/_DUTs/ITF_FB_Logger">ITF_FB_Logger</a></summary>

Auto-generated description for AddStringParam (returns ITF_FB_Logger).

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sParamName` | `T_MaxString` | INPUT |  |
| `i_sValue` | `T_MaxString` | INPUT |  |

#### Returns
**[ITF_FB_Logger](GSBF_Common/POUs/5_Auxiliary/Logging/_DUTs/ITF_FB_Logger)** - s ITF_FB_Logger).
</details>

<details>
<summary><strong>m_AddUIntParam</strong> → <a href="GSBF_Common/POUs/5_Auxiliary/Logging/_DUTs/ITF_FB_Logger">ITF_FB_Logger</a></summary>

Auto-generated description for AddUIntParam (returns ITF_FB_Logger).

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sParamName` | `T_MaxString` | INPUT |  |
| `i_nValue` | `ULINT` | INPUT |  |

#### Returns
**[ITF_FB_Logger](GSBF_Common/POUs/5_Auxiliary/Logging/_DUTs/ITF_FB_Logger)** - s ITF_FB_Logger).
</details>

<details>
<summary><strong>m_AddWordParam</strong> → <a href="GSBF_Common/POUs/5_Auxiliary/Logging/_DUTs/ITF_FB_Logger">ITF_FB_Logger</a></summary>

Auto-generated description for AddWordParam (returns ITF_FB_Logger).

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sParamName` | `T_MaxString` | INPUT |  |
| `i_nValue` | `LWORD` | INPUT |  |

#### Returns
**[ITF_FB_Logger](GSBF_Common/POUs/5_Auxiliary/Logging/_DUTs/ITF_FB_Logger)** - s ITF_FB_Logger).
</details>

<details>
<summary><strong>m_Direct</strong></summary>

Auto-generated description for Direct.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_eSeverity` | [E_LogSeverity](GSBF_Common/DUTs/E_LogSeverity) | INPUT |  |
| `i_sPosition` | `T_MaxString` | INPUT |  |
| `i_sPouName` | `T_MaxString` | INPUT |  |
| `i_sInstance` | `T_MaxString` | INPUT |  |
| `i_sDescription` | `T_MaxString` | INPUT |  |

</details>

<details>
<summary><strong>m_Finish</strong></summary>

Auto-generated description for Finish.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_eSeverity` | [E_LogSeverity](GSBF_Common/DUTs/E_LogSeverity) | INPUT |  |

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
<summary><strong>m_InitLog</strong> → <a href="GSBF_Common/POUs/5_Auxiliary/Logging/_DUTs/ITF_FB_Logger">ITF_FB_Logger</a></summary>

Auto-generated description for InitLog (returns ITF_FB_Logger).

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sPosition` | `T_MaxString` | INPUT |  |
| `i_sPouName` | `T_MaxString` | INPUT |  |
| `i_sInstance` | `T_MaxString` | INPUT |  |
| `i_sDescription` | `T_MaxString` | INPUT |  |

#### Returns
**[ITF_FB_Logger](GSBF_Common/POUs/5_Auxiliary/Logging/_DUTs/ITF_FB_Logger)** - s ITF_FB_Logger).
</details>

