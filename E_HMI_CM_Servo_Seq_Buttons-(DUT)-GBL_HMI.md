
<div style="margin-bottom: 12px;">
	<a href="GBL_HMI-library" style="text-decoration:none;">⬅️ Back to GBL_HMI Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GBL_HMI](GBL_HMI-library)

Source: [GBL_HMI/POUs/4_Control_Modules/HMI_CM_Servo/DUT/E_HMI_CM_Servo_Seq_Buttons.TcDUT](https://github.com/Gain-Automation-Technology/GBL_HMI/blob/main/GBL_HMI/POUs/4_Control_Modules/HMI_CM_Servo/DUT/E_HMI_CM_Servo_Seq_Buttons.TcDUT)

# E_HMI_CM_Servo_Seq_Buttons (ENUM)

## Structure

```mermaid
classDiagram
    class E_HMI_CM_Servo_Seq_Buttons {
        <<enumeration>>
        Idle = c_nSeqIdle
        Start = c_nSeqStart
        Busy
        JogToPos
        JogToPosBusy
        JogForward
        JogForwardBusy
        JogReverse
        JogReverseBusy
        ResetReference
        ReferenceDrive
        SetZero
        Stop
        SetReferenceToPos
        SetReferenceToPosWait
        Ready = c_nSeqReady
        Error = c_nSeqError
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_HMI_CM_Servo_Seq_Buttons enumClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `Idle` |``| `c_nSeqIdle` | Idle step, do nothing |
| `Start` |``| `c_nSeqStart` | First step executed after a reset of the sequence |
| `Busy` |``| `` |  |
| `JogToPos` |``| `` |  |
| `JogToPosBusy` |``| `` |  |
| `JogForward` |``| `` |  |
| `JogForwardBusy` |``| `` |  |
| `JogReverse` |``| `` |  |
| `JogReverseBusy` |``| `` |  |
| `ResetReference` |``| `` |  |
| `ReferenceDrive` |``| `` |  |
| `SetZero` |``| `` |  |
| `Stop` |``| `` |  |
| `SetReferenceToPos` |``| `` |  |
| `SetReferenceToPosWait` |``| `` |  |
| `Ready` |``| `c_nSeqReady` | Module is ready, ready step is only executed once |
| `Error` |``| `c_nSeqError` | Module has an error, error step is only executed once |

## Declaration

```st
{attribute 'qualified_only'}
{attribute 'strict'}
TYPE E_HMI_CM_Servo_Seq_Buttons :
(
	Idle				:= c_nSeqIdle,		// Idle step, do nothing
	Start				:= c_nSeqStart,		// First step executed after a reset of the sequence
	
	Busy,
	JogToPos,
	JogToPosBusy,
	JogForward,
	JogForwardBusy,
	JogReverse,
	JogReverseBusy,
	ResetReference,
	ReferenceDrive,
	SetZero,
	Stop,
	SetReferenceToPos,
	SetReferenceToPosWait,
	
	Ready				:= c_nSeqReady,	// Module is ready, ready step is only executed once
	Error				:= c_nSeqError	// Module has an error, error step is only executed once
);
END_TYPE
```

