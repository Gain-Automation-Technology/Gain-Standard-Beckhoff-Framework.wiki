
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Statistics/FB_RunningTime.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Statistics/FB_RunningTime.TcPOU)

# FB_RunningTime (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)- [Locals](#locals)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_RunningTime {
        +m_Main()
        +p_sInstancePath : FB_Base
        +i_bCmdReset : BOOL
        +i_bStaRunning : BOOL
        +q_nRunningHours : DINT
        +q_nRunningMinutes : DINT
        +q_nRunningSeconds : DINT
        +s_nRunningHours : DINT
        +s_nSecondCount : DINT
        +s_nSystemTime : DINT
        +s_nSystemTimeOld : DINT
    }

    class FB_Base {
    }

    FB_RunningTime --|> FB_Base : extends
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| i_bCmdReset | Input | BOOL | FB_RunningTime | Request reset running hours |
| i_bStaRunning | Input | BOOL | FB_RunningTime | Status running (enable counting) |
| m_Main | Method |  | FB_RunningTime | Main method of the FB |
| q_nRunningHours | Output | DINT | FB_RunningTime | Actual running hours |
| q_nRunningMinutes | Output | DINT | FB_RunningTime | Actual running minuts |
| q_nRunningSeconds | Output | DINT | FB_RunningTime | Actual running seconds |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GSBF_Common)
## Inputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_bCmdReset` | `BOOL` | Request reset running hours |
| `i_bStaRunning` | `BOOL` | Status running (enable counting) |

## Outputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `q_nRunningHours` | `DINT` | Actual running hours |
| `q_nRunningMinutes` | `DINT` | Actual running minuts |
| `q_nRunningSeconds` | `DINT` | Actual running seconds |


## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_nRunningHours` | `DINT` |  |
| `s_nSecondCount` | `DINT` |  |
| `s_nSystemTime` | `DINT` |  |
| `s_nSystemTimeOld` | `DINT` |  |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
