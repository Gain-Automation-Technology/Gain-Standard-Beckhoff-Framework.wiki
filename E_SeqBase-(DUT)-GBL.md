
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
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

| Name | Type | Init |
| ---- | ---- | ---- |
| `Idle` |``| `c_nSeqIdle,		// Idle step, do nothing` |
| `Start` |``| `c_nSeqStart,		// First step executed after a start osr of the sequence` |
| `Ready` |``| `c_nSeqReady,		// Sequence is ready.` |
| `Error` |``| `c_nSeqError		// Sequence is in error step.` |

