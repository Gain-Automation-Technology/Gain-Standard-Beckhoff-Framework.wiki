
<div style="margin-bottom: 12px;">
	<a href="GSBF_HMI-library" style="text-decoration:none;">⬅️ Back to GSBF_HMI Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_HMI](GSBF_HMI-library)

Source: [GSBF_HMI/POUs/5_Auxiliary/HMI/Hmi_Button/DUTs/ST_HmiButton.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_HMI/blob/main/GSBF_HMI/POUs/5_Auxiliary/HMI/Hmi_Button/DUTs/ST_HmiButton.TcDUT)

# ST_HmiButton (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_HmiButton {
        ST_HmiButtonToHmi stToHmi
        ST_HmiButtonFromHmi stFromHmi
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_HmiButton structClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `stToHmi` |[ST_HmiButtonToHmi](ST_HmiButtonToHmi-%28DUT%29-GSBF_HMI)| `` |  |
| `stFromHmi` |[ST_HmiButtonFromHmi](ST_HmiButtonFromHmi-%28DUT%29-GSBF_HMI)| `` |  |

## Declaration

```st
TYPE ST_HmiButton :
STRUCT
	stToHmi		: ST_HmiButtonToHmi;
	stFromHmi	: ST_HmiButtonFromHmi;		
END_STRUCT

END_TYPE
```

