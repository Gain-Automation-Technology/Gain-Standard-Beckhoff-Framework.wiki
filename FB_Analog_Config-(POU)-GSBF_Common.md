
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/_DUTs/FB_Analog_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/IO/_DUTs/FB_Analog_Config.TcPOU)

# FB_Analog_Config (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Locals](#locals)
## Class Diagram

```mermaid
classDiagram
    class FB_Analog_Config {
        +m_Main() : FB_Base
        +p_bLimitValToMinMax
        +p_fInMax
        +p_fInMin
        +p_fOutMax
        +p_fOutMin
        +p_sInstancePath : FB_Base
        +s_fInMin : LREAL
        +s_fInMax : LREAL
        +s_fOutMin : LREAL
        +s_fOutMax : LREAL
        +s_bLimitValToMinMax : BOOL
    }

    class FB_Base {
    }

    FB_Analog_Config --|> FB_Base : extends

    class ITF_Analog_Config {
        <<interface>>
    }

    FB_Analog_Config ..|> ITF_Analog_Config : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_Main | Method |  | [FB_Base](FB_Base-%28POU%29-GSBF_Common) | Main method of the FB |
| p_bLimitValToMinMax | Property | Bool | FB_Analog_Config | Get/Set configuration |
| p_fInMax | Property | LReal | FB_Analog_Config | Get/Set configuration |
| p_fInMin | Property | LReal | FB_Analog_Config | Get/Set configuration |
| p_fOutMax | Property | LReal | FB_Analog_Config | Get/Set configuration |
| p_fOutMin | Property | LReal | FB_Analog_Config | Get/Set configuration |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GSBF_Common)



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_fInMin` | `LREAL` | Min value of analogue input in int |
| `s_fInMax` | `LREAL` | Max value of analogue input in int |
| `s_fOutMin` | `LREAL` | Min value of analogue input in int |
| `s_fOutMax` | `LREAL` | Max value of analogue input in int |
| `s_bLimitValToMinMax` | `BOOL` | Limit the scaled value to the min max scaled value |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bLimitValToMinMax` | `Bool` | FB_Analog_Config | Get/Set configuration |
| `p_fInMax` | `LReal` | FB_Analog_Config | Get/Set configuration |
| `p_fInMin` | `LReal` | FB_Analog_Config | Get/Set configuration |
| `p_fOutMax` | `LReal` | FB_Analog_Config | Get/Set configuration |
| `p_fOutMin` | `LReal` | FB_Analog_Config | Get/Set configuration |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods

<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
