
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/_DUTs/E_CM_Servo_Seq_WritePositionBias.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/_DUTs/E_CM_Servo_Seq_WritePositionBias.TcDUT)

# E_CM_Servo_Seq_WritePositionBias (ENUM)

## Structure

```mermaid
classDiagram
    class E_CM_Servo_Seq_WritePositionBias {
        &lt;&lt;enumeration&gt;&gt;
        Idle = c_nSeqIdle,		// Idle step, do nothing
        Start = c_nSeqStart,		// First step executed after a reset of the sequence
        WriteBiasReInitEncoder
        WriteBiasWrite
        SetPosition
        SetReferenceFlag
        StartReference
        Stop
        Abort
        Ready = c_nSeqReady,	// Module is ready, ready step is only executed once
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_CM_Servo_Seq_WritePositionBias enumClass
```

## Members

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `Idle` |``| `c_nSeqIdle,		// Idle step, do nothing` |  |
| `Start` |``| `c_nSeqStart,		// First step executed after a reset of the sequence` |  |
| `WriteBiasReInitEncoder` |``| `` |  |
| `WriteBiasWrite` |``| `` |  |
| `SetPosition` |``| `` |  |
| `SetReferenceFlag` |``| `` |  |
| `StartReference` |``| `` |  |
| `Stop` |``| `` |  |
| `Abort` |``| `` |  |
| `Ready` |``| `c_nSeqReady,	// Module is ready, ready step is only executed once` |  |
| `Error` |``| `c_nSeqError	// Module has an error, error step is only executed once` |  |

## Declaration

```st
(* Enum for CM_Servo_Base, sequence for referencing axis *)
{attribute &#39;qualified_only&#39;}
{attribute &#39;strict&#39;}
{attribute &#39;to_string&#39;}
TYPE E_CM_Servo_Seq_WritePositionBias :
(
	Idle				:= c_nSeqIdle,		// Idle step, do nothing
	Start				:= c_nSeqStart,		// First step executed after a reset of the sequence
	
	
	WriteBiasReInitEncoder,
	WriteBiasWrite,
	
	SetPosition,
	SetReferenceFlag,
	StartReference,
	Stop,
	Abort,
	
	Ready				:= c_nSeqReady,	// Module is ready, ready step is only executed once
	Error				:= c_nSeqError	// Module has an error, error step is only executed once	
);
END_TYPE
```

