
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/1_Management_Layer/MachineControlsManagement/_DUTs/E_MachineControlsManager_Type.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/MachineControlsManagement/_DUTs/E_MachineControlsManager_Type.TcDUT)

# E_MachineControlsManager_Type (ENUM)

## Structure

```mermaid
classDiagram
    class E_MachineControlsManager_Type {
        <<enumeration>>
        UserDefined = 0
        StartBtnAndStopBtn = 1
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_MachineControlsManager_Type enumClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `UserDefined` |``| `0` | Mode manager type: undefined by default. Create a sequence in _m_ControlUserDefined |
| `StartBtnAndStopBtn` |``| `1` | Mode manage type: Control by Start button(Run in production mode |

## Declaration

```st
{attribute 'qualified_only'}
{attribute 'strict'}
{attribute 'to_string'}
TYPE E_MachineControlsManager_Type :
(
	UserDefined							:= 0,	// Mode manager type: undefined by default. Create a sequence in _m_ControlUserDefined 
	StartBtnAndStopBtn					:= 1,	// Mode manage type: Control by Start button(Run in production mode) and Stop button(Run in manual mode)
	StartBtnAndStopBtnAndModeSelector	:= 2	// Mode manage type: Control by Start button(Go to Execute state from Idle State), Stop button(Go to Stop/Idle state) and Mode request from HMI
);
END_TYPE
```

