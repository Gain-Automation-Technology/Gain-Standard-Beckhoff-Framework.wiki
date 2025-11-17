
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Sequence/FB_SeqTimer.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Sequence/FB_SeqTimer.TcPOU)

# FB_SeqTimer (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)- [Locals](#locals)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_SeqTimer {
        +m_Main()
        +p_sInstancePath : FB_Base
        +i_nSeq : INT
        +q_tmStepTime : TIME
        +q_bEntry : BOOL
        +s_nOldSeq : INT
        +s_tonSeq : TON
    }

    class FB_Base {
    }

    FB_SeqTimer --|> FB_Base : extends
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| i_nSeq | Input | INT | FB_SeqTimer | Current Sequencer state |
| m_Main | Method |  | FB_SeqTimer | Main method of the FB. |
| q_bEntry | Output | BOOL | FB_SeqTimer | 1st time step active (Entry) |
| q_tmStepTime | Output | TIME | FB_SeqTimer | Step active time |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GSBF_Common)
## Inputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_nSeq` | `INT` | Current Sequencer state |

## Outputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `q_tmStepTime` | `TIME` | Step active time |
| `q_bEntry` | `BOOL` | 1st time step active (Entry) |


## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_nOldSeq` | `INT` |  |
| `s_tonSeq` | `TON` |  |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB.
</details>
