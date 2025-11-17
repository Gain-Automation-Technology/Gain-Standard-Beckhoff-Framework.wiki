
<div style="margin-bottom: 12px;">
	<a href="GSBF_License-library" style="text-decoration:none;">⬅️ Back to GSBF_License Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_License](GSBF_License-library)

Source: [GSBF_License/POUs/1_Management_Layer/LicenseManagement/DUTs/E_FB_License_ShutDown.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_License/blob/main/GSBF_License/POUs/1_Management_Layer/LicenseManagement/DUTs/E_FB_License_ShutDown.TcDUT)

# E_FB_License_ShutDown (ENUM)

## Structure

```mermaid
classDiagram
    class E_FB_License_ShutDown {
        <<enumeration>>
        Idle
        CheckForManipulation
        Wait10s
        GetAllLicensesFromSystem
        CheckOemLicense
        CheckFingerPrint
        ShutDown_Wait
        ShutDown_ShowMessage
        ShutDown_WaitPackmlState
        ShutDown_Execute
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_FB_License_ShutDown enumClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `Idle` |``| `` |  |
| `CheckForManipulation` |``| `` |  |
| `Wait10s` |``| `` |  |
| `GetAllLicensesFromSystem` |``| `` |  |
| `CheckOemLicense` |``| `` |  |
| `CheckFingerPrint` |``| `` |  |
| `ShutDown_Wait` |``| `` |  |
| `ShutDown_ShowMessage` |``| `` |  |
| `ShutDown_WaitPackmlState` |``| `` |  |
| `ShutDown_Execute` |``| `` |  |

## Declaration

```st
{attribute 'qualified_only'}
{attribute 'strict'}
{attribute 'conditionalshow'}
{attribute 'conditionalshow_all_locals'}
TYPE E_FB_License_ShutDown :
(
	Idle,
	CheckForManipulation,
	Wait10s,
	GetAllLicensesFromSystem,
	CheckOemLicense,
	CheckFingerPrint,
	ShutDown_Wait,
	ShutDown_ShowMessage, 
	ShutDown_WaitPackmlState,
	ShutDown_Execute
	
);
END_TYPE
```

