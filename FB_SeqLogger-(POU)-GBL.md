

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# FB_SeqLogger (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Sequence/FB_SeqLogger.TcPOU](GBL/POUs/5_Auxiliary/Sequence/FB_SeqLogger.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)- [Methods](#methods)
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
    }

    class FB_Base {
    }

    FB_SeqLogger --|> FB_Base : extends
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_SeqLogger | m_Main | Method | Main method implementation |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_nSeq` | `INT` | `` | Current Sequencer state |
| `i_sTextSeqName` | `STRING(50)` | `` | text with Sequencer name to be printed within the message |
| `i_sTextSeqStep` | `STRING(100)` | `` | text with Sequencer step name to be printen within the message |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bEntry` | `BOOL` | `` | 1st time step active (Entry) |



## Methods

<details>
<summary><strong>m_Main</strong></summary>

Main method implementation
</details>
