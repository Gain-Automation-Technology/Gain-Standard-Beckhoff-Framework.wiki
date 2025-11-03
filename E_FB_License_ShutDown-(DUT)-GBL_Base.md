
<div style="margin-bottom: 12px;">
	<a href="GBL_Base-library" style="text-decoration:none;">⬅️ Back to GBL_Base Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GBL_Base](GBL_Base-library)

Source: [GBL_Base/POUs/1_Management_Layer/LicenseManagement/DUTs/E_FB_License_ShutDown.TcDUT](https://github.com/Gain-Automation-Technology/GBL_Base/blob/main/GBL_Base/POUs/1_Management_Layer/LicenseManagement/DUTs/E_FB_License_ShutDown.TcDUT)

# E_FB_License_ShutDown (ENUM)

## Structure

```mermaid
classDiagram
    class E_FB_License_ShutDown {
        &lt;&lt;enumeration&gt;&gt;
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

