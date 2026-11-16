
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/1_Management_Layer/MachineControlsManagement/_DUTs/E_MachineControlsManager_Seq_Logic.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/MachineControlsManagement/_DUTs/E_MachineControlsManager_Seq_Logic.TcDUT)

# E_MachineControlsManager_Seq_Logic (ENUM)

## Class Diagram

```mermaid
classDiagram
    class E_MachineControlsManager_Seq_Logic {
        <<enumeration>>
        Idle = c_nSeqIdle
        Start = c_nSeqStart
        Starting,
        Stopping,
        Ready = c_nSeqReady
        Error = c_nSeqError
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_MachineControlsManager_Seq_Logic:::enumClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `Idle` |``| `c_nSeqIdle` | Idle step, do nothing |
| `Start` |``| `c_nSeqStart` | Waiting for start or stop command |
| `Starting,` |``| `` | Machine is in starting state |
| `Stopping,` |``| `` | Machine is in stopping state |
| `Ready` |``| `c_nSeqReady` | not used |
| `Error` |``| `c_nSeqError` | not used |

