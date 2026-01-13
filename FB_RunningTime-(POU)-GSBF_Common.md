
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Statistics/FB_RunningTime.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Statistics/FB_RunningTime.TcPOU)


# FB_RunningTime (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Properties](#properties)
- [Methods](#methods)

Counts the total number of seconds, minuts and hours that an object has been running.<br>Accuracy in seconds.<br>The total number of running hours, minuts and seconds can be reset.

## Class Diagram
```mermaid
classDiagram
    class FB_RunningTime {
        +i_bCmdReset : BOOL
        +i_bStaRunning : BOOL
        +q_nRunningHours : DINT
        +q_nRunningMinutes : DINT
        +q_nRunningSeconds : DINT
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_Main()
    }

    class FB_Base {
    }

    FB_RunningTime --|> FB_Base : extends
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_bCmdReset` | `BOOL` |  | Request reset running hours |
| `i_bStaRunning` | `BOOL` |  | Status running (enable counting) |




## Outputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `q_nRunningHours` | `DINT` |  | Actual running hours |
| `q_nRunningMinutes` | `DINT` |  | Actual running minuts |
| `q_nRunningSeconds` | `DINT` |  | Actual running seconds |







## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
