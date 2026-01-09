
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_FB_LogWriter (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Logging/_DUTs/ITF_FB_LogWriter.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Logging/_DUTs/ITF_FB_LogWriter.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class ITF_FB_LogWriter {
        <<interface>>
        +m_AddParam() BOOL
        +m_Finish() BOOL
        +m_InitLog()
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_FB_LogWriter:::interfaceClass
```

## Methods

<details>
<summary><strong>m_AddParam</strong> → BOOL</summary>

Auto-generated description for AddParam (returns BOOL).

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sParamName` | `T_MaxString` | INPUT | Parameter name |
| `i_sValue` | `T_MaxString` | INPUT | Value |

#### Returns
**BOOL** - s BOOL).
</details>

<details>
<summary><strong>m_Finish</strong> → BOOL</summary>

Auto-generated description for Finish (returns BOOL).

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_eSeverity` | [E_LogSeverity](E_LogSeverity-%28DUT%29-GSBF_Common) | INPUT | Severity |

#### Returns
**BOOL** - s BOOL).
</details>

<details>
<summary><strong>m_InitLog</strong></summary>

Auto-generated description for InitLog.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sPosition` | `T_MaxString` | INPUT | Position |
| `i_sPouName` | `T_MaxString` | INPUT | POU name |
| `i_sInstance` | `T_MaxString` | INPUT | Instance |
| `i_sDescription` | `T_MaxString` | INPUT | Description |

</details>

