
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Lenze_i5xx/_DUTs/Sequencers/E_CM_MotorVFD_Lenze_i5x_DriveInit.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Lenze_i5xx/_DUTs/Sequencers/E_CM_MotorVFD_Lenze_i5x_DriveInit.TcDUT)

# E_CM_MotorVFD_Lenze_i5x_DriveInit (ENUM)

## Structure

```mermaid
classDiagram
    class E_CM_MotorVFD_Lenze_i5x_DriveInit {
        &lt;&lt;enumeration&gt;&gt;
        Idle = c_nSeqIdle,		// Idle step, do nothing
        Start = c_nSeqStart,		// First step executed after a reset of the sequence
        WaitForConnection
        ReadParameters
        FactoryReset
        WriteParameters
        SaveParameters
        Ready = c_nSeqReady,	// Module is ready, ready step is only executed once
        Error = c_nSeqError	// Module has an error, error step is only executed once
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_CM_MotorVFD_Lenze_i5x_DriveInit enumClass
```

## Members

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `Idle` |``| `c_nSeqIdle,		// Idle step, do nothing` |  |
| `Start` |``| `c_nSeqStart,		// First step executed after a reset of the sequence` |  |
| `WaitForConnection` |``| `` |  |
| `ReadParameters` |``| `` |  |
| `FactoryReset` |``| `` |  |
| `WriteParameters` |``| `` |  |
| `SaveParameters` |``| `` |  |
| `Ready` |``| `c_nSeqReady,	// Module is ready, ready step is only executed once` |  |
| `Error` |``| `c_nSeqError	// Module has an error, error step is only executed once` |  |

## Declaration

```st
(* Enumeration for sequencer of the drive initialisation of a Lenze i5xx VFD. *)
{attribute &#39;qualified_only&#39;}
{attribute &#39;strict&#39;}
{attribute &#39;to_string&#39;}
TYPE E_CM_MotorVFD_Lenze_i5x_DriveInit :
(
	Idle				:= c_nSeqIdle,		// Idle step, do nothing
	Start				:= c_nSeqStart,		// First step executed after a reset of the sequence
	
	WaitForConnection,
	ReadParameters,
	FactoryReset,
	WriteParameters,
	SaveParameters,
	
	Ready				:= c_nSeqReady,	// Module is ready, ready step is only executed once
	Error				:= c_nSeqError	// Module has an error, error step is only executed once	
);
END_TYPE
```

