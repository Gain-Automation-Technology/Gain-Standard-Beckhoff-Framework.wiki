
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/DigitalInput/_Config/FB_DigitalInput_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/IO/DigitalInput/_Config/FB_DigitalInput_Config.TcPOU)


# FB_DigitalInput_Config (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [InOuts](#inouts)
- [Properties](#properties)
- [Methods](#methods)


## Class Diagram
```mermaid
classDiagram
    class FB_DigitalInput_Config {
        +m_Main() : FB_Base
        +p_bCfgInvert
        +p_tmOffDelay
        +p_tmOnDelay
        +p_sInstancePath : FB_Base
    }

    class FB_BaseExt_Config {
    }

    FB_DigitalInput_Config --|> FB_BaseExt_Config : extends

    class ITF_DigitalInput_Config {
        <<interface>>
    }

    FB_DigitalInput_Config ..|> ITF_DigitalInput_Config : implements
```










## Properties
| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bCfgInvert` | `Bool` | FB_DigitalInput_Config | Get/Set configuration |
| `p_tmOffDelay` | `TIME` | FB_DigitalInput_Config | Get/Set configuration |
| `p_tmOnDelay` | `TIME` | FB_DigitalInput_Config | Get/Set configuration |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods
<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
