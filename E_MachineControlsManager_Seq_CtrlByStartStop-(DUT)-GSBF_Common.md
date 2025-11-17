
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/1_Management_Layer/MachineControlsManagement/_DUTs/E_MachineControlsManager_Seq_CtrlByStartStop.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/MachineControlsManagement/_DUTs/E_MachineControlsManager_Seq_CtrlByStartStop.TcDUT)

# E_MachineControlsManager_Seq_CtrlByStartStop (ENUM)

## Structure

```mermaid
classDiagram
    class E_MachineControlsManager_Seq_CtrlByStartStop {
        <<enumeration>>
        Idle = c_nSeqIdle
        Start = c_nSeqStart
        GoToMode_CheckActModeAndState
        GoToMode_SetMode
        GoToMode_Stop
        GoToMode_Start
        Ready = c_nSeqReady
        Error = c_nSeqError
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_MachineControlsManager_Seq_CtrlByStartStop enumClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `Idle` |``| `c_nSeqIdle` |  |
| `Start` |``| `c_nSeqStart` |  |
| `GoToMode_CheckActModeAndState` |``| `` |  |
| `GoToMode_SetMode` |``| `` |  |
| `GoToMode_Stop` |``| `` |  |
| `GoToMode_Start` |``| `` |  |
| `Ready` |``| `c_nSeqReady` |  |
| `Error` |``| `c_nSeqError` |  |

## Declaration

```st
{attribute 'qualified_only'}
{attribute 'strict'}
{attribute 'to_string'}
TYPE E_MachineControlsManager_Seq_CtrlByStartStop :
(
	Idle	:= c_nSeqIdle,
	Start	:= c_nSeqStart,
	
	GoToMode_CheckActModeAndState,
	GoToMode_SetMode,
	GoToMode_Stop,
	GoToMode_Start,
	
	Ready	:= c_nSeqReady,
	Error	:= c_nSeqError
);
END_TYPE
```

