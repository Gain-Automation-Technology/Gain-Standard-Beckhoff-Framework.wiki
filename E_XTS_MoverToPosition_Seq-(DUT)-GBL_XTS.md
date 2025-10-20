
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL_XTS Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GBL_XTS](GBL_XTS-library)

Source: [GBL_XTS/POUs/5_Auxiliary/XTS/XTS_Manager/DUTs/E_XTS_MoverToPosition_Seq.TcDUT](https://github.com/Gain-Automation-Technology/GBL_XTS/blob/main/GBL_XTS/POUs/5_Auxiliary/XTS/XTS_Manager/DUTs/E_XTS_MoverToPosition_Seq.TcDUT)

# E_XTS_MoverToPosition_Seq (ENUM)

## Members

| Name | Type | Init |
| ---- | ---- | ---- |
| `Idle` |``| `c_nSeqIdle,		// Idle step, do nothing` |
| `Start` |``| `c_nSeqStart,		// First step executed after a reset of the sequence` |
| `StartMove2Position` |``| `` |
| `StartMove2PositionBusy` |``| `` |
| `StartMove2PositionReverse` |``| `` |
| `StartMove2PositionReverseBusy` |``| `` |
| `MoverBlockedByStation` |``| `` |
| `MoverBusyAtStation` |``| `` |
| `ReadyAtStation` |``| `c_nSeqReady,	// Module is ready, ready step is only executed once` |
| `Error` |``| `c_nSeqError	// Module has an error, error step is only executed once` |

## Enumeration

```mermaid
classDiagram
    class E_XTS_MoverToPosition_Seq {
        +Idle = c_nSeqIdle
        +do nothing
	Start				:= c_nSeqStart = 
        +StartMove2PositionBusy = 
        +StartMove2PositionReverse = 
        +StartMove2PositionReverseBusy = 
        +MoverBlockedByStation = 
        +MoverBusyAtStation = 
        +ReadyAtStation = c_nSeqReady
        +ready step is only executed once
	Error				:= c_nSeqError = 
        +error step is only executed once = 
    }
```

## Values

| Name | Value |
| ---- | ----- |
| `Idle` | `c_nSeqIdle` |
| `do nothing
	Start				:= c_nSeqStart` | `` |
| `StartMove2PositionBusy` | `` |
| `StartMove2PositionReverse` | `` |
| `StartMove2PositionReverseBusy` | `` |
| `MoverBlockedByStation` | `` |
| `MoverBusyAtStation` | `` |
| `ReadyAtStation` | `c_nSeqReady` |
| `ready step is only executed once
	Error				:= c_nSeqError` | `` |
| `error step is only executed once` | `` |

## Declaration

```st
(* Enum for XTS_Station, Main sequence *)
{attribute &#39;qualified_only&#39;}
{attribute &#39;strict&#39;}
{attribute &#39;to_string&#39;}
TYPE E_XTS_MoverToPosition_Seq :
(
	Idle				:= c_nSeqIdle,		// Idle step, do nothing
	Start				:= c_nSeqStart,		// First step executed after a reset of the sequence

	
	StartMove2Position,
	StartMove2PositionBusy,
	
	StartMove2PositionReverse,
	StartMove2PositionReverseBusy,

	MoverBlockedByStation,
	MoverBusyAtStation,

	ReadyAtStation			:= c_nSeqReady,	// Module is ready, ready step is only executed once
	Error				:= c_nSeqError	// Module has an error, error step is only executed once
);
END_TYPE
```

