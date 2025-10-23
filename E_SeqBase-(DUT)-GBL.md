
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Sequence/_DUTs/E_SeqBase.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Sequence/_DUTs/E_SeqBase.TcDUT)

# E_SeqBase (ENUM)

## Structure

```mermaid
classDiagram
    class E_SeqBase {
        &lt;&lt;enumeration&gt;&gt;
        Idle = c_nSeqIdle,		// Idle step, do nothing
        Start = c_nSeqStart,		// First step executed after a start osr of the sequence
        Ready = c_nSeqReady,		// Sequence is ready.
        Error = c_nSeqError		// Sequence is in error step.
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_SeqBase enumClass
```

## Members

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `Idle` |``| `c_nSeqIdle,		// Idle step, do nothing` |  |
| `Start` |``| `c_nSeqStart,		// First step executed after a start osr of the sequence` |  |
| `Ready` |``| `c_nSeqReady,		// Sequence is ready.` |  |
| `Error` |``| `c_nSeqError		// Sequence is in error step.` |  |

## Declaration

```st
(* Enumeration that is used for sequencers. *)
{attribute &#39;qualified_only&#39;}
{attribute &#39;strict&#39;}
{attribute &#39;to_string&#39;}
TYPE E_SeqBase :
(
	Idle		:= c_nSeqIdle,		// Idle step, do nothing
	Start		:= c_nSeqStart,		// First step executed after a start osr of the sequence
	Ready		:= c_nSeqReady,		// Sequence is ready.
	Error		:= c_nSeqError		// Sequence is in error step.
);
END_TYPE
```

