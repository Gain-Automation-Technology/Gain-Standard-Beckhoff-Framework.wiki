
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/_DUTs/E_CM_Servo_Seq_NCWriteBoolParam.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/_DUTs/E_CM_Servo_Seq_NCWriteBoolParam.TcDUT)

# E_CM_Servo_Seq_NCWriteBoolParam (ENUM)

## Structure

```mermaid
classDiagram
    class E_CM_Servo_Seq_NCWriteBoolParam {
        &lt;&lt;enumeration&gt;&gt;
        Idle = c_nSeqIdle,		// Idle step, do nothing
        Start = c_nSeqStart,		// First step executed after a reset of the sequence
        Busy
        Reset
        Ready = c_nSeqReady,	// Module is ready, ready step is only executed once
        Error = c_nSeqError	// Module has an error, error step is only executed once
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_CM_Servo_Seq_NCWriteBoolParam enumClass
```

## Members

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `Idle` |``| `c_nSeqIdle,		// Idle step, do nothing` |  |
| `Start` |``| `c_nSeqStart,		// First step executed after a reset of the sequence` |  |
| `Busy` |``| `` |  |
| `Reset` |``| `` |  |
| `Ready` |``| `c_nSeqReady,	// Module is ready, ready step is only executed once` |  |
| `Error` |``| `c_nSeqError	// Module has an error, error step is only executed once` |  |

## Declaration

```st
(* Enum for m_NCWriteBoolParam sequence *)
{attribute &#39;qualified_only&#39;}
{attribute &#39;strict&#39;}
{attribute &#39;to_string&#39;}
TYPE E_CM_Servo_Seq_NCWriteBoolParam :
(
	Idle				:= c_nSeqIdle,		// Idle step, do nothing
	Start				:= c_nSeqStart,		// First step executed after a reset of the sequence
	
	Busy,
	Reset,
	
	Ready				:= c_nSeqReady,	// Module is ready, ready step is only executed once
	Error				:= c_nSeqError	// Module has an error, error step is only executed once	
);
END_TYPE
```

