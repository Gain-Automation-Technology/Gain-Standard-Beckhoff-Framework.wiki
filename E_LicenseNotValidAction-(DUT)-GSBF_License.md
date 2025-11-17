
<div style="margin-bottom: 12px;">
	<a href="GSBF_License-library" style="text-decoration:none;">⬅️ Back to GSBF_License Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_License](GSBF_License-library)

Source: [GSBF_License/POUs/1_Management_Layer/LicenseManagement/DUTs/E_LicenseNotValidAction.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_License/blob/main/GSBF_License/POUs/1_Management_Layer/LicenseManagement/DUTs/E_LicenseNotValidAction.TcDUT)

# E_LicenseNotValidAction (ENUM)

## Structure

```mermaid
classDiagram
    class E_LicenseNotValidAction {
        <<enumeration>>
        Invalid,				// Default/invalid value (should not be used
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_LicenseNotValidAction enumClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `Invalid,				// Default/invalid value (should not be used` |``| `` |  |

## Declaration

```st
{attribute 'qualified_only'}
{attribute 'strict'}
{attribute 'conditionalshow'}
{attribute 'conditionalshow_all_locals'}
TYPE E_LicenseNotValidAction :
(
	Invalid,				// Default/invalid value (should not be used)
	NoAction,				// No action at invalid license
	ConfigMode				// Go to Twincat configmode after xx time
);
END_TYPE
```

