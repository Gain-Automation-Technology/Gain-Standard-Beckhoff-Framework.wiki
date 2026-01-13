
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Sequence/FB_SeqTimer.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Sequence/FB_SeqTimer.TcPOU)


# FB_SeqTimer (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Properties](#properties)
- [Methods](#methods)

The FunctionBlock FB_SeqTimer is used as a timer that keeps track of the time a step is active.<br>As an input the FB receives the current sequencer state.<br>As an output the FB gives the active step time and a boolean whether the step is active for the first time.

## Class Diagram
```mermaid
classDiagram
    class FB_SeqTimer {
        +i_nSeq : INT
        +q_tmStepTime : TIME
        +q_bEntry : BOOL
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_Main()
    }

    class FB_Base {
    }

    FB_SeqTimer --|> FB_Base : extends
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_nSeq` | `INT` |  | Current Sequencer state |




## Outputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `q_tmStepTime` | `TIME` |  | Step active time |
| `q_bEntry` | `BOOL` |  | 1st time step active (Entry) |







## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB.
</details>
