
<div style="margin-bottom: 12px;">
	<a href="GBL_HMI-library" style="text-decoration:none;">⬅️ Back to GBL_HMI Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GBL_HMI](GBL_HMI-library)

Source: [GBL_HMI/POUs/5_Auxiliary/HMI/Hmi_Button/DUTs/ST_ToHmi.TcDUT](https://github.com/Gain-Automation-Technology/GBL_HMI/blob/main/GBL_HMI/POUs/5_Auxiliary/HMI/Hmi_Button/DUTs/ST_ToHmi.TcDUT)

# ST_ToHmi (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_ToHmi {
        BOOL bEnabled
        BOOL bState
        BOOL bInvisible
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_ToHmi structClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `bEnabled` |`BOOL`| `` |  |
| `bState` |`BOOL`| `` |  |
| `bInvisible` |`BOOL`| `` |  |

## Declaration

```st
TYPE ST_ToHmi :
STRUCT
	bEnabled	: BOOL;
	bState		: BOOL;
	bInvisible	: BOOL;
END_STRUCT
END_TYPE
```

