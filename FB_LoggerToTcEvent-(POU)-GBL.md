
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_LoggerToTcEvent (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Logging/FB_LoggerToTcEvent.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Logging/FB_LoggerToTcEvent.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_LoggerToTcEvent {
        +m_AddParam()
        +m_Finish()
        +m_InitLog()
        +m_Main()
        +m_AddHmi(): BOOL
        +p_eSeverityLevel
        +p_sCfgSeperationChars
        +p_stDebugEventEntry
    }

    class FB_Base {
    }

    FB_LoggerToTcEvent --|> FB_Base : extends

    class ITF_FB_LogWriter {
        <<interface>>
    }

    FB_LoggerToTcEvent ..|> ITF_FB_LogWriter : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_FB_LogWriter`


## Methods

<details>
<summary><strong>_m_Init</strong></summary>

Initialization, set initial data.

</details>

<details>
<summary><strong>_m_InitEvents</strong></summary>

Initialization, set initial data.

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

## Properties

<details>
<summary><strong>p_eSeverityLevel</strong></summary>

```st
PROPERTY p_eSeverityLevel
```

</details>

<details>
<summary><strong>p_sCfgSeperationChars</strong></summary>

```st
PROPERTY p_sCfgSeperationChars
```

</details>

<details>
<summary><strong>p_stDebugEventEntry</strong></summary>

```st
PROPERTY p_stDebugEventEntry
```

</details>

<details>
<summary><strong>p_stErrorEventEntry</strong></summary>

```st
PROPERTY p_stErrorEventEntry
```

</details>

<details>
<summary><strong>p_stFatalEventEntry</strong></summary>

```st
PROPERTY p_stFatalEventEntry
```

</details>

<details>
<summary><strong>p_stInfoEventEntry</strong></summary>

```st
PROPERTY p_stInfoEventEntry
```

</details>

<details>
<summary><strong>p_stTraceEventEntry</strong></summary>

```st
PROPERTY p_stTraceEventEntry
```

</details>

<details>
<summary><strong>p_stWarningEventEntry</strong></summary>

```st
PROPERTY p_stWarningEventEntry
```

</details>

