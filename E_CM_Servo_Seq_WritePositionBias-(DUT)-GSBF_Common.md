
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/_DUTs/E_CM_Servo_Seq_WritePositionBias.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/_DUTs/E_CM_Servo_Seq_WritePositionBias.TcDUT)

# E_CM_Servo_Seq_WritePositionBias (ENUM)

## Class Diagram

```mermaid
classDiagram
    class E_CM_Servo_Seq_WritePositionBias {
        <<enumeration>>
        Idle = c_nSeqIdle
        Start = c_nSeqStart
        WriteBiasReInitEncoder,
        WriteBiasWrite,
        SetPosition,
        SetReferenceFlag,
        Ready = c_nSeqReady
        Error = c_nSeqError
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_CM_Servo_Seq_WritePositionBias:::enumClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `Idle` |``| `c_nSeqIdle` | Idle step, do nothing |
| `Start` |``| `c_nSeqStart` | First step executed after a reset of the sequence |
| `WriteBiasReInitEncoder,` |``| `` | Reinit encoder parameters, this is nessesary before writing parameter. |
| `WriteBiasWrite,` |``| `` | Write bias |
| `SetPosition,` |``| `` | Simulation active, set postion directly instead of writing bias |
| `SetReferenceFlag,` |``| `` | Simulation active, set home flag directly |
| `Ready` |``| `c_nSeqReady` | Module is ready, ready step is only executed once |
| `Error` |``| `c_nSeqError` | Module has an error, error step is only executed once |

