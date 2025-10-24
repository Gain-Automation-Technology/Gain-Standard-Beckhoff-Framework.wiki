
<div style="margin-bottom: 12px;">
	<a href="GBL_Base-library" style="text-decoration:none;">⬅️ Back to GBL_Base Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GBL_Base](GBL_Base-library)

Source: [GBL_Base/POUs/1_Management_Layer/LicenseManagement/DUTs/E_LicenseNotValidAction.TcDUT](https://github.com/Gain-Automation-Technology/GBL_Base/blob/main/GBL_Base/POUs/1_Management_Layer/LicenseManagement/DUTs/E_LicenseNotValidAction.TcDUT)

# E_LicenseNotValidAction (ENUM)

## Structure

```mermaid
classDiagram
    class E_LicenseNotValidAction {
        &lt;&lt;enumeration&gt;&gt;
        Invalid,				// Default/invalid value (should not be used
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_LicenseNotValidAction enumClass
```

## Members

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `Invalid,				// Default/invalid value (should not be used` |``| `` |  |

## Declaration

```st
{attribute &#39;qualified_only&#39;}
{attribute &#39;strict&#39;}
{attribute &#39;conditionalshow&#39;}
{attribute &#39;conditionalshow_all_locals&#39;}
TYPE E_LicenseNotValidAction :
(
	Invalid,				// Default/invalid value (should not be used)
	NoAction,				// No action at invalid license
	ConfigMode				// Go to Twincat configmode after xx time
);
END_TYPE
```

