
<div style="margin-bottom: 12px;">
	<a href="GBL_Base-library" style="text-decoration:none;">⬅️ Back to GBL_Base Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GBL_Base](GBL_Base-library)

Source: [GBL_Base/POUs/1_Management_Layer/LicenseManagement/DUTs/ST_FingerPrint.TcDUT](https://github.com/Gain-Automation-Technology/GBL_Base/blob/main/GBL_Base/POUs/1_Management_Layer/LicenseManagement/DUTs/ST_FingerPrint.TcDUT)

# ST_FingerPrint (ENUM)

## Structure

```mermaid
classDiagram
    class ST_FingerPrint {
        &lt;&lt;enumeration&gt;&gt;
        sId = &#39;00000000-0000-0000-0000-000000000000&#39;
        tmActionDelay = T#1D
        eNotValidAction = E_LicenseNotValidAction.Invalid
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class ST_FingerPrint enumClass
```

## Members

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `sId` |`STRING(36)`| `&#39;00000000-0000-0000-0000-000000000000&#39;` |  |
| `tmActionDelay` |`TIME`| `T#1D` |  |
| `eNotValidAction` |[E_LicenseNotValidAction](E_LicenseNotValidAction-%28DUT%29-GBL_Base)| `E_LicenseNotValidAction.Invalid` |  |

## Declaration

```st
{attribute &#39;qualified_only&#39;}
{attribute &#39;strict&#39;}
{attribute &#39;conditionalshow&#39;}
{attribute &#39;conditionalshow_all_locals&#39;}
TYPE ST_FingerPrint :
STRUCT
	sId					: STRING(36) := &#39;00000000-0000-0000-0000-000000000000&#39;;						 
	tmActionDelay		: TIME := T#1D;	
	eNotValidAction		: E_LicenseNotValidAction := E_LicenseNotValidAction.Invalid;
END_STRUCT
END_TYPE
```

