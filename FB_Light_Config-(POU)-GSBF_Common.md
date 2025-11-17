
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/Light/_Config/FB_Light_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/IO/Light/_Config/FB_Light_Config.TcPOU)

# FB_Light_Config (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Locals](#locals)
## Class Diagram

```mermaid
classDiagram
    class FB_Light_Config {
        +m_Main() : FB_Base
        +p_itfLight
        +p_tmCfgFlashTimeOff
        +p_tmCfgFlashTimeOn
        +p_sInstancePath : FB_Base
        +s_itfLight : ITF_DigitalOutput_Config
        +s_tmCfgFlashTimeOn : TIME
        +s_tmCfgFlashTimeOff : TIME
    }

    class FB_BaseExt_Config {
    }

    FB_Light_Config --|> FB_BaseExt_Config : extends

    class ITF_Light_Config {
        <<interface>>
    }

    FB_Light_Config ..|> ITF_Light_Config : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_Main | Method |  | [FB_Base](FB_Base-%28POU%29-GSBF_Common) | Main method of the FB |
| [p_itfLight](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) | Property | ITF_DigitalOutput_Config | FB_Light_Config | Get/Set configuration |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |
| p_tmCfgFlashTimeOff | Property | TIME | FB_Light_Config | Get/Set configuration |
| p_tmCfgFlashTimeOn | Property | TIME | FB_Light_Config | Get/Set configuration |

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt_Config](FB_BaseExt_Config-%28POU%29-GSBF_Common)



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_itfLight` | [ITF_DigitalOutput_Config](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) | Config for digital output light |
| `s_tmCfgFlashTimeOn` | `TIME` | Time flash on |
| `s_tmCfgFlashTimeOff` | `TIME` | Time flash off |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_itfLight` | `ITF_DigitalOutput_Config` | FB_Light_Config | Get/Set configuration |
| `p_tmCfgFlashTimeOff` | `TIME` | FB_Light_Config | Get/Set configuration |
| `p_tmCfgFlashTimeOn` | `TIME` | FB_Light_Config | Get/Set configuration |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods

<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
