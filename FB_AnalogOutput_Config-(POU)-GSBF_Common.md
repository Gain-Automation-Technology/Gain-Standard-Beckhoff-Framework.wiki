
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/AnalogOutput/_Config/FB_AnalogOutput_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/IO/AnalogOutput/_Config/FB_AnalogOutput_Config.TcPOU)

# FB_AnalogOutput_Config (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)

## Class Diagram

```mermaid
classDiagram
    class FB_AnalogOutput_Config {
        +m_Main() : FB_Base
        +p_bLimitValToMinMax : FB_Analog_Config
        +p_fInMax : FB_Analog_Config
        +p_fInMin : FB_Analog_Config
        +p_fOutMax : FB_Analog_Config
        +p_fOutMin : FB_Analog_Config
        +p_sInstancePath : FB_Base
    }

    class FB_Analog_Config {
    }

    FB_AnalogOutput_Config --|> FB_Analog_Config : extends

    class ITF_AnalogOutput_config {
        <<interface>>
    }

    FB_AnalogOutput_Config ..|> ITF_AnalogOutput_config : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_Main | Method |  | [FB_Base](FB_Base-%28POU%29-GSBF_Common) | Main method of the FB |
| p_bLimitValToMinMax | Property | Bool | [FB_Analog_Config](FB_Analog_Config-%28POU%29-GSBF_Common) | Get/Set configuration |
| p_fInMax | Property | LReal | [FB_Analog_Config](FB_Analog_Config-%28POU%29-GSBF_Common) | Get/Set configuration |
| p_fInMin | Property | LReal | [FB_Analog_Config](FB_Analog_Config-%28POU%29-GSBF_Common) | Get/Set configuration |
| p_fOutMax | Property | LReal | [FB_Analog_Config](FB_Analog_Config-%28POU%29-GSBF_Common) | Get/Set configuration |
| p_fOutMin | Property | LReal | [FB_Analog_Config](FB_Analog_Config-%28POU%29-GSBF_Common) | Get/Set configuration |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Analog_Config](FB_Analog_Config-%28POU%29-GSBF_Common)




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
