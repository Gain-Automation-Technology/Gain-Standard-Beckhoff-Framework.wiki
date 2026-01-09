
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/_DUTs/E_CM_Servo_Seq_Home.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/_DUTs/E_CM_Servo_Seq_Home.TcDUT)

# E_CM_Servo_Seq_Home (ENUM)

## Class Diagram

```mermaid
classDiagram
    class E_CM_Servo_Seq_Home {
        <<enumeration>>
        Idle = c_nSeqIdle
        Start = c_nSeqStart
        SetPosition,
        SetHomeFlag,
        StartHoming,
        Stop,
        Abort,
        Ready = c_nSeqReady
        Error = c_nSeqError
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_CM_Servo_Seq_Home:::enumClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `Idle` |``| `c_nSeqIdle` | Idle step, do nothing |
| `Start` |``| `c_nSeqStart` | First step executed after a reset of the sequence |
| `SetPosition,` |``| `` | set position, only used when no fysical axis is configured |
| `SetHomeFlag,` |``| `` | Set home flag to homed |
| `StartHoming,` |``| `` | Start beckhoff MC_Home sequence |
| `Stop,` |``| `` | Stop homing, after homing error |
| `Abort,` |``| `` | Abort homing, after homing abort command |
| `Ready` |``| `c_nSeqReady` | Module is ready, ready step is only executed once |
| `Error` |``| `c_nSeqError` | Module has an error, error step is only executed once |

