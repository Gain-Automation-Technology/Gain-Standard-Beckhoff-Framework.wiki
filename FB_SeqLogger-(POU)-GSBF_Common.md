
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Sequence/FB_SeqLogger.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Sequence/FB_SeqLogger.TcPOU)


# FB_SeqLogger (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Properties](#properties)
- [Methods](#methods)

/  Funtion to be called to print a message as an event of Windows<br>/  Only prints a message when sequencer is changing it's case

## Class Diagram
```mermaid
classDiagram
    class FB_SeqLogger {
        +i_nSeq : INT
        +i_sTextSeqName : STRING(50)
        +i_sTextSeqStep : STRING(100)
        +q_bEntry : BOOL
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_Main()
    }

    class FB_Base {
    }

    FB_SeqLogger --|> FB_Base : extends
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_nSeq` | `INT` |  | Current Sequencer state |
| `i_sTextSeqName` | `STRING(50)` |  | text with Sequencer name to be printed within the message |
| `i_sTextSeqStep` | `STRING(100)` |  | text with Sequencer step name to be printen within the message |




## Outputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `q_bEntry` | `BOOL` |  | 1st time step active (Entry) |







## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
<details>
<summary><strong>m_Main</strong></summary>

Auto-generated description for Main.
</details>
