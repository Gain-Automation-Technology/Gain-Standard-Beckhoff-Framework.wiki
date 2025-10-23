
<div style="margin-bottom: 12px;">
	<a href="GBL_XTS-library" style="text-decoration:none;">⬅️ Back to GBL_XTS Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GBL_XTS](GBL_XTS-library)

Source: [GBL_XTS/POUs/5_Auxiliary/XTS/XTS_Environment/DUTs/E_FB_XTS_Environment_Seq_Main.TcDUT](https://github.com/Gain-Automation-Technology/GBL_XTS/blob/main/GBL_XTS/POUs/5_Auxiliary/XTS/XTS_Environment/DUTs/E_FB_XTS_Environment_Seq_Main.TcDUT)

# E_FB_XTS_Environment_Seq_Main (ENUM)

## Structure

```mermaid
classDiagram
    class E_FB_XTS_Environment_Seq_Main {
        &lt;&lt;enumeration&gt;&gt;
        Idle = c_nSeqIdle,		// Idle step, do nothing
        Start = c_nSeqStart,		// First step executed after a reset of the sequence
        WaitDrivesReady
        CheckAllPositionsValid
        DetectMover1
        Busy
        Reset
        Ready = c_nSeqReady,	// Module is ready, ready step is only executed once
        Error = c_nSeqError	// Module has an error, error step is only executed once
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_FB_XTS_Environment_Seq_Main enumClass
```

## Members

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `Idle` |``| `c_nSeqIdle,		// Idle step, do nothing` |  |
| `Start` |``| `c_nSeqStart,		// First step executed after a reset of the sequence` |  |
| `WaitDrivesReady` |``| `` |  |
| `CheckAllPositionsValid` |``| `` |  |
| `DetectMover1` |``| `` |  |
| `Busy` |``| `` |  |
| `Reset` |``| `` |  |
| `Ready` |``| `c_nSeqReady,	// Module is ready, ready step is only executed once` |  |
| `Error` |``| `c_nSeqError	// Module has an error, error step is only executed once` |  |

## Declaration

```st
(* Enum for FB_XTS_Environment, Main sequence *)
{attribute &#39;qualified_only&#39;}
{attribute &#39;strict&#39;}
{attribute &#39;to_string&#39;}
TYPE E_FB_XTS_Environment_Seq_Main :
(
	Idle					:= c_nSeqIdle,		// Idle step, do nothing
	Start				:= c_nSeqStart,		// First step executed after a reset of the sequence
	
	
	WaitDrivesReady,
	CheckAllPositionsValid,
	DetectMover1,
	
		
	Busy,
	Reset,

	Ready				:= c_nSeqReady,	// Module is ready, ready step is only executed once
	Error				:= c_nSeqError	// Module has an error, error step is only executed once
);
END_TYPE
```

