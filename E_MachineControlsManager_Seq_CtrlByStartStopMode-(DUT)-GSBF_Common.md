
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/1_Management_Layer/MachineControlsManagement/_DUTs/E_MachineControlsManager_Seq_CtrlByStartStopMode.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/MachineControlsManagement/_DUTs/E_MachineControlsManager_Seq_CtrlByStartStopMode.TcDUT)

# E_MachineControlsManager_Seq_CtrlByStartStopMode (ENUM)

## Structure

```mermaid
classDiagram
    class E_MachineControlsManager_Seq_CtrlByStartStopMode {
        <<enumeration>>
        Idle = c_nSeqIdle
        Start = c_nSeqStart
        BtnStart_Cmd
        BtnStop_Cmd
        Ready = c_nSeqReady
        Error = c_nSeqError
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_MachineControlsManager_Seq_CtrlByStartStopMode enumClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `Idle` |``| `c_nSeqIdle` |  |
| `Start` |``| `c_nSeqStart` |  |
| `BtnStart_Cmd` |``| `` |  |
| `BtnStop_Cmd` |``| `` |  |
| `Ready` |``| `c_nSeqReady` |  |
| `Error` |``| `c_nSeqError` |  |

## Declaration

```st
{attribute 'qualified_only'}
{attribute 'strict'}
{attribute 'to_string'}
TYPE E_MachineControlsManager_Seq_CtrlByStartStopMode :
(
	Idle	:= c_nSeqIdle,
	Start	:= c_nSeqStart,
	
	BtnStart_Cmd,
	BtnStop_Cmd,
	
	Ready	:= c_nSeqReady,
	Error	:= c_nSeqError
);
END_TYPE
```

