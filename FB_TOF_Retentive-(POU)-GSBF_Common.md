
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Timers/FB_TOF_Retentive.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Timers/FB_TOF_Retentive.TcPOU)

# FB_TOF_Retentive (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)- [Locals](#locals)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_TOF_Retentive {
        +m_Main()
        +p_sInstancePath : FB_Base
        +i_bIN : BOOL
        +i_bReset : BOOL
        +i_tmPT : TIME
        +q_bQ : BOOL
        +q_tmET : TIME
        +s_fbGetCurTaskIdx : GETCURTASKINDEX
        +s_tmCycletime : TIME
    }

    class FB_Base {
    }

    FB_TOF_Retentive --|> FB_Base : extends
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| i_bIN | Input | BOOL | FB_TOF_Retentive | Start Timer |
| i_bReset | Input | BOOL | FB_TOF_Retentive | Reset Timer |
| i_tmPT | Input | TIME | FB_TOF_Retentive | Total delay Time |
| m_Main | Method |  | FB_TOF_Retentive | Main method of the FB |
| q_bQ | Output | BOOL | FB_TOF_Retentive | Output |
| q_tmET | Output | TIME | FB_TOF_Retentive | Time count |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GSBF_Common)
## Inputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_bIN` | `BOOL` | Start Timer |
| `i_bReset` | `BOOL` | Reset Timer |
| `i_tmPT` | `TIME` | Total delay Time |

## Outputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `q_bQ` | `BOOL` | Output |
| `q_tmET` | `TIME` | Time count |


## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_fbGetCurTaskIdx` | `GETCURTASKINDEX` |  |
| `s_tmCycletime` | `TIME` |  |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
