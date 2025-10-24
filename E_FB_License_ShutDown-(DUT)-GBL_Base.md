
<div style="margin-bottom: 12px;">
	<a href="GBL_Base-library" style="text-decoration:none;">⬅️ Back to GBL_Base Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GBL_Base](GBL_Base-library)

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

| Name | Type | Init | Description |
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
{attribute &#39;qualified_only&#39;}
{attribute &#39;strict&#39;}
{attribute &#39;conditionalshow&#39;}
{attribute &#39;conditionalshow_all_locals&#39;}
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

