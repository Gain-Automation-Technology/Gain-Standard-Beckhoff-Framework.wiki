
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/StackLight/_Config/FB_StackLight_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/StackLight/_Config/FB_StackLight_Config.TcPOU)

# FB_StackLight_Config (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Locals](#locals)
## Class Diagram

```mermaid
classDiagram
    class FB_StackLight_Config {
        +m_Main() : FB_Base
        +p_itfDoHorn
        +p_itfDoStackLight_Blue
        +p_itfDoStackLight_Green
        +p_itfDoStackLight_Orange
        +p_itfDoStackLight_Red
        +p_itfDoStackLight_White
        +p_tmStackLight_FlashTime
        +p_sInstancePath : FB_Base
        +s_itfDoStackLight_Red : ITF_DigitalOutput_Config
        +s_itfDoStackLight_Orange : ITF_DigitalOutput_Config
        +s_itfDoStackLight_Blue : ITF_DigitalOutput_Config
        +s_itfDoStackLight_Green : ITF_DigitalOutput_Config
        +s_itfDoStackLight_White : ITF_DigitalOutput_Config
        +s_itfDoHorn : ITF_DigitalOutput_Config
        +s_tmStackLight_FlashTime : TIME
    }

    class FB_BaseExt_Config {
    }

    FB_StackLight_Config --|> FB_BaseExt_Config : extends

    class ITF_StackLight_Config {
        <<interface>>
    }

    FB_StackLight_Config ..|> ITF_StackLight_Config : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_Main | Method |  | [FB_Base](FB_Base-%28POU%29-GSBF_Common) | Main method of the FB |
| [p_itfDoHorn](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) | Property | ITF_DigitalOutput_Config | FB_StackLight_Config | Get/Set configuration |
| [p_itfDoStackLight_Blue](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) | Property | ITF_DigitalOutput_Config | FB_StackLight_Config | Get/Set configuration |
| [p_itfDoStackLight_Green](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) | Property | ITF_DigitalOutput_Config | FB_StackLight_Config | Get/Set configuration |
| [p_itfDoStackLight_Orange](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) | Property | ITF_DigitalOutput_Config | FB_StackLight_Config | Get/Set configuration |
| [p_itfDoStackLight_Red](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) | Property | ITF_DigitalOutput_Config | FB_StackLight_Config | Get/Set configuration |
| [p_itfDoStackLight_White](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) | Property | ITF_DigitalOutput_Config | FB_StackLight_Config | Get/Set configuration |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |
| p_tmStackLight_FlashTime | Property | TIME | FB_StackLight_Config | Get/Set configuration |

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt_Config](FB_BaseExt_Config-%28POU%29-GSBF_Common)



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_itfDoStackLight_Red` | [ITF_DigitalOutput_Config](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) | Digital outputs |
| `s_itfDoStackLight_Orange` | [ITF_DigitalOutput_Config](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) |  |
| `s_itfDoStackLight_Blue` | [ITF_DigitalOutput_Config](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) |  |
| `s_itfDoStackLight_Green` | [ITF_DigitalOutput_Config](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) |  |
| `s_itfDoStackLight_White` | [ITF_DigitalOutput_Config](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) |  |
| `s_itfDoHorn` | [ITF_DigitalOutput_Config](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) |  |
| `s_tmStackLight_FlashTime` | `TIME` | Duration of a flash of the stacklights. |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_itfDoHorn` | `ITF_DigitalOutput_Config` | FB_StackLight_Config | Get/Set configuration |
| `p_itfDoStackLight_Blue` | `ITF_DigitalOutput_Config` | FB_StackLight_Config | Get/Set configuration |
| `p_itfDoStackLight_Green` | `ITF_DigitalOutput_Config` | FB_StackLight_Config | Get/Set configuration |
| `p_itfDoStackLight_Orange` | `ITF_DigitalOutput_Config` | FB_StackLight_Config | Get/Set configuration |
| `p_itfDoStackLight_Red` | `ITF_DigitalOutput_Config` | FB_StackLight_Config | Get/Set configuration |
| `p_itfDoStackLight_White` | `ITF_DigitalOutput_Config` | FB_StackLight_Config | Get/Set configuration |
| `p_tmStackLight_FlashTime` | `TIME` | FB_StackLight_Config | Get/Set configuration |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods

<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
