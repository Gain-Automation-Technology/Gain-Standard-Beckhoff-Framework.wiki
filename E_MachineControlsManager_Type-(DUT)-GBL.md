
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/MachineControlsManagement/_DUTs/E_MachineControlsManager_Type.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/1_Management_Layer/MachineControlsManagement/_DUTs/E_MachineControlsManager_Type.TcDUT)

# E_MachineControlsManager_Type (UNKNOWN)

## Enumeration

```mermaid
classDiagram
    class E_MachineControlsManager_Type {
        +UserDefined = 0
        +Stop button(Go to Stop/Idle state) and Mode request from HMI = 
    }
```

## Values

| Name | Value |
| ---- | ----- |
| `UserDefined` | `0` |
| `Stop button(Go to Stop/Idle state) and Mode request from HMI` | `` |

## Declaration

```st
{attribute &#39;qualified_only&#39;}
{attribute &#39;strict&#39;}
{attribute &#39;to_string&#39;}
TYPE E_MachineControlsManager_Type :
(
	UserDefined							:= 0,	// Mode manager type: undefined by default. Create a sequence in _m_ControlUserDefined 
	StartBtnAndStopBtn					:= 1,	// Mode manage type: Control by Start button(Run in production mode) and Stop button(Run in manual mode)
	StartBtnAndStopBtnAndModeSelector	:= 2	// Mode manage type: Control by Start button(Go to Execute state from Idle State), Stop button(Go to Stop/Idle state) and Mode request from HMI
);
END_TYPE
```

