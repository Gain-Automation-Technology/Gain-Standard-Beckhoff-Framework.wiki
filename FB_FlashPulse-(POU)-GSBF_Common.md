
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Timers/FB_FlashPulse.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Timers/FB_FlashPulse.TcPOU)


# FB_FlashPulse (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Properties](#properties)
- [Methods](#methods)

Function to create a pulse with an adjustable time ON and OFF.

## Class Diagram
```mermaid
classDiagram
    class FB_FlashPulse {
        +i_bEnable : BOOL
        +i_tmON : TIME
        +i_tmOFF : TIME
        +q_bStaActive : BOOL
        +q_bStaActiveOsr : BOOL
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_Main()
    }

    class FB_Base {
    }

    FB_FlashPulse --|> FB_Base : extends
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_bEnable` | `BOOL` |  | Enable |
| `i_tmON` | `TIME` |  | Time Q = TRUE |
| `i_tmOFF` | `TIME` |  | Time Q = FALSE |




## Outputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `q_bStaActive` | `BOOL` |  | Output pulse on. |
| `q_bStaActiveOsr` | `BOOL` |  | One shot rising at pulse on. |







## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
