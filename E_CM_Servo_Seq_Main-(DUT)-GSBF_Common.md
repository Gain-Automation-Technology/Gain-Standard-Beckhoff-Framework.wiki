[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/_DUTs/E_CM_Servo_Seq_Main.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/POUs/4_Control_Modules/Motion/_DUTs/E_CM_Servo_Seq_Main.TcDUT)


# E_CM_Servo_Seq_Main (ENUM)


## Class Diagram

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
    class E_CM_Servo_Seq_Main:::enumClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `Idle` |``| `c_nSeqIdle` | Idle step, do nothing |
| `Start` |``| `c_nSeqStart` | First step executed after a reset of the sequence |
| `EnableReset` |``| `` | Reset the drive and NC task (MC_Reset) |
| `Enable` |``| `` | Set power on axis (MC_Power) |
| `Busy` |``| `` | Axis in motion state |
| `Disable` |``| `` | Set poewr off axis (MC_Power) |
| `Reset` |``| `` | Reset drive and NC task (MC_Reset) |
| `Ready` |``| `c_nSeqReady` | Module is ready, ready step is only executed once |
| `Error` |``| `c_nSeqError` | Module has an error, error step is only executed once |

