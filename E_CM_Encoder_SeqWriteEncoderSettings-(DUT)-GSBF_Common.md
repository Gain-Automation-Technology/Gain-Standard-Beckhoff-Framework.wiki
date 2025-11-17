
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder/_DUTs/E_CM_Encoder_SeqWriteEncoderSettings.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder/_DUTs/E_CM_Encoder_SeqWriteEncoderSettings.TcDUT)

# E_CM_Encoder_SeqWriteEncoderSettings (ENUM)

## Structure

```mermaid
classDiagram
    class E_CM_Encoder_SeqWriteEncoderSettings {
        <<enumeration>>
        Idle = c_nSeqIdle
        Start = c_nSeqStart
        WriteParam1
        WriteParam2
        Ready = c_nSeqReady
        Error = c_nSeqError
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_CM_Encoder_SeqWriteEncoderSettings enumClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `Idle` |``| `c_nSeqIdle` | Idle step, do nothing |
| `Start` |``| `c_nSeqStart` | First step executed after a reset of the sequence |
| `WriteParam1` |``| `` |  |
| `WriteParam2` |``| `` |  |
| `Ready` |``| `c_nSeqReady` | Module is ready, ready step is only executed once |
| `Error` |``| `c_nSeqError` | Module has an error, error step is only executed once |

## Declaration

```st
(* Enum for CM_Encoder, sequence to write encoder settings *)
{attribute 'qualified_only'}
{attribute 'strict'}
{attribute 'to_string'}
TYPE E_CM_Encoder_SeqWriteEncoderSettings :
(
	Idle				:= c_nSeqIdle,		// Idle step, do nothing
	Start				:= c_nSeqStart,		// First step executed after a reset of the sequence

	WriteParam1,
	WriteParam2,

	Ready				:= c_nSeqReady,	// Module is ready, ready step is only executed once
	Error				:= c_nSeqError	// Module has an error, error step is only executed once
);
END_TYPE
```

