
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL_XTS Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GBL_XTS](GBL_XTS-library)

Source: [GBL_XTS/POUs/4_Control_Modules/CM_MotionGroup_Base/_DUTs/E_CM_MotionGroup_Base_Seq_Base.TcDUT](https://github.com/Gain-Automation-Technology/GBL_XTS/blob/main/GBL_XTS/POUs/4_Control_Modules/CM_MotionGroup_Base/_DUTs/E_CM_MotionGroup_Base_Seq_Base.TcDUT)

# E_CM_MotionGroup_Base_Seq_Base (ENUM)

## Structure

```mermaid
classDiagram
    class E_CM_MotionGroup_Base_Seq_Base {
        &lt;&lt;enumeration&gt;&gt;
        Idle = c_nSeqIdle,		// Idle step, do nothing
        Start = c_nSeqStart,		// First step executed after a reset of the sequence
        Busy
        Ready = c_nSeqReady,	// Module is ready, ready step is only executed once
        Error = c_nSeqError	// Module has an error, error step is only executed once
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_CM_MotionGroup_Base_Seq_Base enumClass
```

## Members

| Name | Type | Init |
| ---- | ---- | ---- |
| `Idle` |``| `c_nSeqIdle,		// Idle step, do nothing` |
| `Start` |``| `c_nSeqStart,		// First step executed after a reset of the sequence` |
| `Busy` |``| `` |
| `Ready` |``| `c_nSeqReady,	// Module is ready, ready step is only executed once` |
| `Error` |``| `c_nSeqError	// Module has an error, error step is only executed once` |

