
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/MachineControlsManagement/_DUTs/E_MachineControlsManager_Seq_CtrlByStartStopMode.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/1_Management_Layer/MachineControlsManagement/_DUTs/E_MachineControlsManager_Seq_CtrlByStartStopMode.TcDUT)

# E_MachineControlsManager_Seq_CtrlByStartStopMode (ENUM)

## Structure

```mermaid
classDiagram
    class E_MachineControlsManager_Seq_CtrlByStartStopMode {
        &lt;&lt;enumeration&gt;&gt;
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

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `Idle` |``| `c_nSeqIdle` |  |
| `Start` |``| `c_nSeqStart` |  |
| `BtnStart_Cmd` |``| `` |  |
| `BtnStop_Cmd` |``| `` |  |
| `Ready` |``| `c_nSeqReady` |  |
| `Error` |``| `c_nSeqError` |  |

## Declaration

```st
{attribute &#39;qualified_only&#39;}
{attribute &#39;strict&#39;}
{attribute &#39;to_string&#39;}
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

