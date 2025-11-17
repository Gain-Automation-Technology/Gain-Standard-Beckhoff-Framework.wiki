
<div style="margin-bottom: 12px;">
	<a href="GSBF_License-library" style="text-decoration:none;">⬅️ Back to GSBF_License Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_License](GSBF_License-library)

Source: [GSBF_License/POUs/1_Management_Layer/LicenseManagement/DUTs/ST_OemLicense.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_License/blob/main/GSBF_License/POUs/1_Management_Layer/LicenseManagement/DUTs/ST_OemLicense.TcDUT)

# ST_OemLicense (ENUM)

## Structure

```mermaid
classDiagram
    class ST_OemLicense {
        <<enumeration>>
        sId = '00000000-0000-0000-0000-000000000000'
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class ST_OemLicense enumClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `sId` |`STRING(36)`| `'00000000-0000-0000-0000-000000000000'` |  |

## Declaration

```st
{attribute 'qualified_only'}
{attribute 'strict'}
{attribute 'conditionalshow'}
{attribute 'conditionalshow_all_locals'}
TYPE ST_OemLicense :
STRUCT
	sId			: STRING(36) := '00000000-0000-0000-0000-000000000000';
END_STRUCT
END_TYPE
```

