
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/StackLight/_Config/FB_StackLight_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/StackLight/_Config/FB_StackLight_Config.TcPOU)


# FB_StackLight_Config (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)


## Class Diagram
```mermaid
classDiagram
    class FB_StackLight_Config {
        +p_itfDoHorn : ITF_DigitalOutput_Config
        +p_itfDoStackLight_Blue : ITF_DigitalOutput_Config
        +p_itfDoStackLight_Green : ITF_DigitalOutput_Config
        +p_itfDoStackLight_Orange : ITF_DigitalOutput_Config
        +p_itfDoStackLight_Red : ITF_DigitalOutput_Config
        +p_itfDoStackLight_White : ITF_DigitalOutput_Config
        +p_tmStackLight_FlashTime : TIME
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_Main() [FB_Base]
    }

    class FB_BaseExt_Config {
    }

    FB_StackLight_Config --|> FB_BaseExt_Config : extends

    class ITF_StackLight_Config {
        <<interface>>
    }

    FB_StackLight_Config ..|> ITF_StackLight_Config : implements
```












## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_itfDoHorn` | `ITF_DigitalOutput_Config` |  | Get/Set configuration |
| `p_itfDoStackLight_Blue` | `ITF_DigitalOutput_Config` |  | Get/Set configuration |
| `p_itfDoStackLight_Green` | `ITF_DigitalOutput_Config` |  | Get/Set configuration |
| `p_itfDoStackLight_Orange` | `ITF_DigitalOutput_Config` |  | Get/Set configuration |
| `p_itfDoStackLight_Red` | `ITF_DigitalOutput_Config` |  | Get/Set configuration |
| `p_itfDoStackLight_White` | `ITF_DigitalOutput_Config` |  | Get/Set configuration |
| `p_tmStackLight_FlashTime` | `TIME` |  | Get/Set configuration |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
