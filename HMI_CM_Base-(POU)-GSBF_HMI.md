
<div style="margin-bottom: 12px;">
	<a href="GSBF_HMI-library" style="text-decoration:none;">⬅️ Back to GSBF_HMI Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_HMI](GSBF_HMI-library)

Source: [GSBF_HMI/POUs/4_Control_Modules/HMI_CM_Base/HMI_CM_Base.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_HMI/blob/main/GSBF_HMI/POUs/4_Control_Modules/HMI_CM_Base/HMI_CM_Base.TcPOU)


# HMI_CM_Base (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Internal Variables](#internal-variables)
- [Properties](#properties)
- [Methods](#methods)

This the base HMI function block for controlling the hmi functionality of modules

## Class Diagram
```mermaid
classDiagram
    class HMI_CM_Base {
        +i_bReqEnableHmiControls : BOOL
        +p_bEnableHmiControls : BOOL
        +m_Main()
    }

    class FB_Base {
    }

    HMI_CM_Base --|> FB_Base : extends
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_bReqEnableHmiControls` | `BOOL` |  | Enable control by Hmi (Manual mode active) |










## HMI Connections
| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_bEnableHmiControls` | `BOOL` |  |

## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bEnableHmiControls` | `BOOL` |  | Manual control by hmi is enabled |

## Methods
<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
