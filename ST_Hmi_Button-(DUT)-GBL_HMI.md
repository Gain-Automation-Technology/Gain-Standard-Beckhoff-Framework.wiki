
<div style="margin-bottom: 12px;">
	<a href="GBL_HMI-library" style="text-decoration:none;">⬅️ Back to GBL_HMI Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GBL_HMI](GBL_HMI-library)

Source: [GBL_HMI/POUs/5_Auxiliary/HMI/Hmi_Button/DUTs/ST_Hmi_Button.TcDUT](https://github.com/Gain-Automation-Technology/GBL_HMI/blob/main/GBL_HMI/POUs/5_Auxiliary/HMI/Hmi_Button/DUTs/ST_Hmi_Button.TcDUT)

# ST_Hmi_Button (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_Hmi_Button {
        ST_ToHmi stToHmi
        ST_FromHmi stFromHmi
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_Hmi_Button structClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `stToHmi` |[ST_ToHmi](ST_ToHmi-%28DUT%29-GBL_HMI)| `` |  |
| `stFromHmi` |[ST_FromHmi](ST_FromHmi-%28DUT%29-GBL_HMI)| `` |  |

## Declaration

```st
TYPE ST_Hmi_Button :
STRUCT
	stToHmi		: ST_ToHmi;
	stFromHmi	: ST_FromHmi;		
END_STRUCT

END_TYPE
```

