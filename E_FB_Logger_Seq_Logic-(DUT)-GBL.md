
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Logging/_DUTs/E_FB_Logger_Seq_Logic.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Logging/_DUTs/E_FB_Logger_Seq_Logic.TcDUT)

# E_FB_Logger_Seq_Logic (ENUM)

## Members

| Name | Type | Init |
| ---- | ---- | ---- |
| `Idle` |``| `c_nSeqIdle,		// Idle step, do nothing` |
| `Start` |``| `c_nSeqStart,		// First step executed after a start osr of the sequence` |
| `Init` |``| `` |
| `OpenFile` |``| `` |
| `WriteToFile` |``| `` |
| `WriteHeader` |``| `` |
| `WaitWriteHeader` |``| `` |
| `WriteData` |``| `` |
| `WaitWriteData` |``| `` |
| `ClosingFile` |``| `` |
| `Ready` |``| `c_nSeqReady,		// Sequence is ready.` |
| `Error` |``| `c_nSeqError		// Sequence is in error step.` |

## Enumeration

```mermaid
classDiagram
    class E_FB_Logger_Seq_Logic {
        +Idle = c_nSeqIdle
        +do nothing
	Start		:= c_nSeqStart = 
        +OpenFile = 
        +WriteToFile = 
        +WriteHeader = 
        +WaitWriteHeader = 
        +WriteData = 
        +WaitWriteData = 
        +ClosingFile = 
        +Ready = c_nSeqReady
    }
```

## Values

| Name | Value |
| ---- | ----- |
| `Idle` | `c_nSeqIdle` |
| `do nothing
	Start		:= c_nSeqStart` | `` |
| `OpenFile` | `` |
| `WriteToFile` | `` |
| `WriteHeader` | `` |
| `WaitWriteHeader` | `` |
| `WriteData` | `` |
| `WaitWriteData` | `` |
| `ClosingFile` | `` |
| `Ready` | `c_nSeqReady` |

## Declaration

```st
(* Enumeration that is used for sequencers. *)
{attribute &#39;qualified_only&#39;}
{attribute &#39;strict&#39;}
{attribute &#39;to_string&#39;}
TYPE E_FB_Logger_Seq_Logic :
(
	Idle		:= c_nSeqIdle,		// Idle step, do nothing
	Start		:= c_nSeqStart,		// First step executed after a start osr of the sequence
	Init,
	OpenFile,
	WriteToFile,
	WriteHeader,
	WaitWriteHeader,
	WriteData,
	WaitWriteData,
	ClosingFile,
	
	Ready		:= c_nSeqReady,		// Sequence is ready.
	Error		:= c_nSeqError		// Sequence is in error step.
);
END_TYPE
```

