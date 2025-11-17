
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Sequence/FB_SeqLogger.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Sequence/FB_SeqLogger.TcPOU)

# FB_SeqLogger (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)- [Locals](#locals)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_SeqLogger {
        +m_Main()
        +p_sInstancePath : FB_Base
        +i_nSeq : INT
        +i_sTextSeqName : STRING(50)
        +i_sTextSeqStep : STRING(100)
        +q_bEntry : BOOL
        +s_sTextTmp1 : STRING
        +s_sTextTmp2 : STRING(255)
        +s_nOldSeq : INT
    }

    class FB_Base {
    }

    FB_SeqLogger --|> FB_Base : extends
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| i_nSeq | Input | INT | FB_SeqLogger | Current Sequencer state |
| i_sTextSeqName | Input | STRING(50) | FB_SeqLogger | text with Sequencer name to be printed within the message |
| i_sTextSeqStep | Input | STRING(100) | FB_SeqLogger | text with Sequencer step name to be printen within the message |
| m_Main | Method |  | FB_SeqLogger | Main method implementation |
| q_bEntry | Output | BOOL | FB_SeqLogger | 1st time step active (Entry) |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GSBF_Common)
## Inputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_nSeq` | `INT` | Current Sequencer state |
| `i_sTextSeqName` | `STRING(50)` | text with Sequencer name to be printed within the message |
| `i_sTextSeqStep` | `STRING(100)` | text with Sequencer step name to be printen within the message |

## Outputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `q_bEntry` | `BOOL` | 1st time step active (Entry) |


## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_sTextTmp1` | `STRING` |  |
| `s_sTextTmp2` | `STRING(255)` |  |
| `s_nOldSeq` | `INT` |  |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods

<details>
<summary><strong>m_Main</strong></summary>

Main method implementation
</details>
