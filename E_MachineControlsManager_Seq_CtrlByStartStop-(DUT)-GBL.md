
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/MachineControlsManagement/_DUTs/E_MachineControlsManager_Seq_CtrlByStartStop.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/1_Management_Layer/MachineControlsManagement/_DUTs/E_MachineControlsManager_Seq_CtrlByStartStop.TcDUT)

# E_MachineControlsManager_Seq_CtrlByStartStop (ENUM)

## Structure

```mermaid
classDiagram
    class E_MachineControlsManager_Seq_CtrlByStartStop {
        &lt;&lt;enumeration&gt;&gt;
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

| Name | Type | Init | Description |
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
{attribute &#39;qualified_only&#39;}
{attribute &#39;strict&#39;}
{attribute &#39;to_string&#39;}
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

