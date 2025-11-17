
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/_DUTs/E_CM_Servo_Seq_Main.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/_DUTs/E_CM_Servo_Seq_Main.TcDUT)

# E_CM_Servo_Seq_Main (ENUM)

## Structure

```mermaid
classDiagram
    class E_CM_Servo_Seq_Main {
        <<enumeration>>
        Idle = c_nSeqIdle
        Start = c_nSeqStart
        EnableReset
        Enable
        Busy
        Disable
        Reset
        Ready = c_nSeqReady
        Error = c_nSeqError
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_CM_Servo_Seq_Main enumClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `Idle` |``| `c_nSeqIdle` | Idle step, do nothing |
| `Start` |``| `c_nSeqStart` | First step executed after a reset of the sequence |
| `EnableReset` |``| `` |  |
| `Enable` |``| `` |  |
| `Busy` |``| `` |  |
| `Disable` |``| `` |  |
| `Reset` |``| `` |  |
| `Ready` |``| `c_nSeqReady` | Module is ready, ready step is only executed once |
| `Error` |``| `c_nSeqError` | Module has an error, error step is only executed once |

## Declaration

```st
(* Enum for CM_Servo_Base, Main sequence *)
{attribute 'qualified_only'}
{attribute 'strict'}
{attribute 'to_string'}
TYPE E_CM_Servo_Seq_Main :
(
	Idle				:= c_nSeqIdle,		// Idle step, do nothing
	Start				:= c_nSeqStart,		// First step executed after a reset of the sequence
	
	EnableReset,
	Enable,

	Busy,

	Disable,
	Reset,

	Ready				:= c_nSeqReady,	// Module is ready, ready step is only executed once
	Error				:= c_nSeqError	// Module has an error, error step is only executed once
);
END_TYPE
```

