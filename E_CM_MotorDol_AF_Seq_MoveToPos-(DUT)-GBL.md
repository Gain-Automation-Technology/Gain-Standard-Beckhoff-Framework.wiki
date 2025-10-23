
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol_AnalogPositionFeedback/_DUTs/Sequencers/E_CM_MotorDol_AF_Seq_MoveToPos.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol_AnalogPositionFeedback/_DUTs/Sequencers/E_CM_MotorDol_AF_Seq_MoveToPos.TcDUT)

# E_CM_MotorDol_AF_Seq_MoveToPos (ENUM)

## Structure

```mermaid
classDiagram
    class E_CM_MotorDol_AF_Seq_MoveToPos {
        &lt;&lt;enumeration&gt;&gt;
        Idle = c_nSeqIdle,		// Idle step, do nothing
        Start = c_nSeqStart,		// First step executed after a reset of the sequence
        Move_Fwd
        Move_Rev
        InPosition
        Ready = c_nSeqReady,	// Module is ready, ready step is only executed once
        Error = c_nSeqError	// Module has an error, error step is only executed once
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_CM_MotorDol_AF_Seq_MoveToPos enumClass
```

## Members

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `Idle` |``| `c_nSeqIdle,		// Idle step, do nothing` |  |
| `Start` |``| `c_nSeqStart,		// First step executed after a reset of the sequence` |  |
| `Move_Fwd` |``| `` |  |
| `Move_Rev` |``| `` |  |
| `InPosition` |``| `` |  |
| `Ready` |``| `c_nSeqReady,	// Module is ready, ready step is only executed once` |  |
| `Error` |``| `c_nSeqError	// Module has an error, error step is only executed once` |  |

## Declaration

```st
(* Enum for CM_MotorDol_AF sequencer *)
{attribute &#39;qualified_only&#39;}
{attribute &#39;strict&#39;}
TYPE E_CM_MotorDol_AF_Seq_MoveToPos :
(
	Idle				:= c_nSeqIdle,		// Idle step, do nothing
	Start				:= c_nSeqStart,		// First step executed after a reset of the sequence
	
	Move_Fwd,
	Move_Rev,
	InPosition,
	
	Ready				:= c_nSeqReady,	// Module is ready, ready step is only executed once
	Error				:= c_nSeqError	// Module has an error, error step is only executed once	
);
END_TYPE
```

