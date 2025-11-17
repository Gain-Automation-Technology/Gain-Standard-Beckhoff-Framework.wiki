
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Sequence/_DUTs/E_SeqBase.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Sequence/_DUTs/E_SeqBase.TcDUT)

# E_SeqBase (ENUM)

## Structure

```mermaid
classDiagram
    class E_SeqBase {
        <<enumeration>>
        Idle = c_nSeqIdle
        Start = c_nSeqStart
        Ready = c_nSeqReady
        Error = c_nSeqError
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_SeqBase enumClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `Idle` |``| `c_nSeqIdle` | Idle step, do nothing |
| `Start` |``| `c_nSeqStart` | First step executed after a start osr of the sequence |
| `Ready` |``| `c_nSeqReady` | Sequence is ready. |
| `Error` |``| `c_nSeqError` | Sequence is in error step. |

## Declaration

```st
(* Enumeration that is used for sequencers. *)
{attribute 'qualified_only'}
{attribute 'strict'}
{attribute 'to_string'}
TYPE E_SeqBase :
(
	Idle		:= c_nSeqIdle,		// Idle step, do nothing
	Start		:= c_nSeqStart,		// First step executed after a start osr of the sequence
	Ready		:= c_nSeqReady,		// Sequence is ready.
	Error		:= c_nSeqError		// Sequence is in error step.
);
END_TYPE
```

