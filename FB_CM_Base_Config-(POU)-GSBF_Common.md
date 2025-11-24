
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Base/_Config/FB_CM_Base_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Base/_Config/FB_CM_Base_Config.TcPOU)


# FB_CM_Base_Config (FUNCTION_BLOCK)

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
    class FB_CM_Base_Config {
        +m_Main() : FB_Base
        +p_stCfgEventEntry
        +p_sInstancePath : FB_Base
    }

    class FB_BaseExt_Config {
    }

    FB_CM_Base_Config --|> FB_BaseExt_Config : extends

    class ITF_CM_Base_Config {
        <<interface>>
    }

    FB_CM_Base_Config ..|> ITF_CM_Base_Config : implements
```










## Properties
| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_stCfgEventEntry` | `TcEventEntry` | FB_CM_Base_Config | Optional. Event entry |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods
<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
