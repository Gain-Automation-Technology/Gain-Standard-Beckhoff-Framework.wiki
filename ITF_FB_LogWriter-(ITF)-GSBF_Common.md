[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Logging/_DUTs/ITF_FB_LogWriter.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/POUs/5_Auxiliary/Logging/_DUTs/ITF_FB_LogWriter.TcIO)


# ITF_FB_LogWriter (ITF)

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

Method to add parameters to logger.
Takes parameters name and value as input.
Returns TRUE when parameters is added.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sParamName` | `T_MaxString` | INPUT | Parameter name |
| `i_sValue` | `T_MaxString` | INPUT | Value |

#### Returns
**BOOL** - Method to add parameters to logger.
Takes parameters name and value as input.
Returns TRUE when parameters is added.
</details>

<details>
<summary><strong>m_Finish</strong> → BOOL</summary>

Method to write the log string containing the header and possible parameters. 
Takes the severity as input.
Returns TRUE if string is written to DB.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_eSeverity` | [E_LogSeverity](E_LogSeverity-%28DUT%29-GSBF_Common) | INPUT | Severity |

#### Returns
**BOOL** - Method to write the log string containing the header and possible parameters. 
Takes the severity as input.
Returns TRUE if string is written to DB.
</details>

<details>
<summary><strong>m_InitLog</strong></summary>

Method to add the header to the logger.
Takes as input the instance name, the method name, function name and a description.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sPosition` | `T_MaxString` | INPUT | Position |
| `i_sPouName` | `T_MaxString` | INPUT | POU name |
| `i_sInstance` | `T_MaxString` | INPUT | Instance |
| `i_sDescription` | `T_MaxString` | INPUT | Description |

</details>

