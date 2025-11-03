
<div style="margin-bottom: 12px;">
	<a href="GBL_Base-library" style="text-decoration:none;">⬅️ Back to GBL_Base Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GBL_Base](GBL_Base-library)

Source: [GBL_Base/POUs/1_Management_Layer/LicenseManagement/DUTs/ST_OemLicense.TcDUT](https://github.com/Gain-Automation-Technology/GBL_Base/blob/main/GBL_Base/POUs/1_Management_Layer/LicenseManagement/DUTs/ST_OemLicense.TcDUT)

# ST_OemLicense (ENUM)

## Structure

```mermaid
classDiagram
    class ST_OemLicense {
        &lt;&lt;enumeration&gt;&gt;
        sId = &#39;00000000-0000-0000-0000-000000000000&#39;
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class ST_OemLicense enumClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `sId` |`STRING(36)`| `&#39;00000000-0000-0000-0000-000000000000&#39;` |  |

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

