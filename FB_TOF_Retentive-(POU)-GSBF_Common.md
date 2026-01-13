
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Timers/FB_TOF_Retentive.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Timers/FB_TOF_Retentive.TcPOU)


# FB_TOF_Retentive (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Properties](#properties)
- [Methods](#methods)

The FunctionBlock FB_TOF_Retentive works as an retentive OFF-delay timer. <br>This means if when i_bIN changes from true to false, the timer stops timing but elapsed time is not reset to zero, in contrast to a normal TOF-timer

## Class Diagram
```mermaid
classDiagram
    class FB_TOF_Retentive {
        +i_bIN : BOOL
        +i_bReset : BOOL
        +i_tmPT : TIME
        +q_bQ : BOOL
        +q_tmET : TIME
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_Main()
    }

    class FB_Base {
    }

    FB_TOF_Retentive --|> FB_Base : extends
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_bIN` | `BOOL` |  | Start Timer |
| `i_bReset` | `BOOL` |  | Reset Timer |
| `i_tmPT` | `TIME` |  | Total delay Time |




## Outputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `q_bQ` | `BOOL` |  | Output |
| `q_tmET` | `TIME` |  | Time count |







## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
