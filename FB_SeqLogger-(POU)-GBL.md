
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_SeqLogger (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Sequence/FB_SeqLogger.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Sequence/FB_SeqLogger.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class FB_SeqLogger {
        +i_nSeq: INT
        +i_sTextSeqName: STRING(50)
        +i_sTextSeqStep: STRING(100)
        +q_bEntry: BOOL
        +m_Main()
        +m_AddHmi(): BOOL
    }

    class FB_Base {
    }

    FB_SeqLogger --|> FB_Base : extends
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: —


## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_nSeq` |`INT`| `` | Current Sequencer state |
| `i_sTextSeqName` |`STRING(50)`| `` | text with Sequencer name to be printed within the message |
| `i_sTextSeqStep` |`STRING(100)`| `` | text with Sequencer step name to be printen within the message |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bEntry` |`BOOL`| `` | 1st time step active (Entry) |


## Methods

<details>
<summary><strong>m_Main</strong></summary>

Main method implementation

</details>

