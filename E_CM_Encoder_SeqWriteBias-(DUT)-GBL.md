
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_Encoder_Base/_DUTs/E_CM_Encoder_SeqWriteBias.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/CM_Encoder_Base/_DUTs/E_CM_Encoder_SeqWriteBias.TcDUT)

# E_CM_Encoder_SeqWriteBias (ENUM)

## Structure

```mermaid
classDiagram
    class E_CM_Encoder_SeqWriteBias {
        &lt;&lt;enumeration&gt;&gt;
        Idle = c_nSeqIdle,		// Idle step, do nothing
        Start = c_nSeqStart,		// First step executed after a reset of the sequence
        ReInit
        WriteBias
        WriteReferenceFlag
        Ready = c_nSeqReady,	// Module is ready, ready step is only executed once
        Error = c_nSeqError	// Module has an error, error step is only executed once
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_CM_Encoder_SeqWriteBias enumClass
```

## Members

| Name | Type | Init |
| ---- | ---- | ---- |
| `Idle` |``| `c_nSeqIdle,		// Idle step, do nothing` |
| `Start` |``| `c_nSeqStart,		// First step executed after a reset of the sequence` |
| `ReInit` |``| `` |
| `WriteBias` |``| `` |
| `WriteReferenceFlag` |``| `` |
| `Ready` |``| `c_nSeqReady,	// Module is ready, ready step is only executed once` |
| `Error` |``| `c_nSeqError	// Module has an error, error step is only executed once` |

