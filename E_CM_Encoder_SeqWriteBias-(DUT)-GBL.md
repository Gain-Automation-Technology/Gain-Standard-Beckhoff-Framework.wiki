
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_Encoder_Base/_DUTs/E_CM_Encoder_SeqWriteBias.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/CM_Encoder_Base/_DUTs/E_CM_Encoder_SeqWriteBias.TcDUT)

# E_CM_Encoder_SeqWriteBias (ENUM)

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

## Enumeration

```mermaid
classDiagram
    class E_CM_Encoder_SeqWriteBias {
        +Idle = c_nSeqIdle
        +do nothing
	Start				:= c_nSeqStart = 
        +WriteBias = 
        +WriteReferenceFlag = 
        +Ready = c_nSeqReady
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
| `WriteBias` | `` |
| `WriteReferenceFlag` | `` |
| `Ready` | `c_nSeqReady` |
| `ready step is only executed once
	Error				:= c_nSeqError` | `` |
| `error step is only executed once` | `` |

## Declaration

```st
(* Enum for CM_Encoder, sequence to write bias *)
{attribute &#39;qualified_only&#39;}
{attribute &#39;strict&#39;}
{attribute &#39;to_string&#39;}
TYPE E_CM_Encoder_SeqWriteBias :
(
	Idle				:= c_nSeqIdle,		// Idle step, do nothing
	Start				:= c_nSeqStart,		// First step executed after a reset of the sequence

	ReInit,	
	WriteBias,
	WriteReferenceFlag,
	
	Ready				:= c_nSeqReady,	// Module is ready, ready step is only executed once
	Error				:= c_nSeqError	// Module has an error, error step is only executed once
);
END_TYPE
```

