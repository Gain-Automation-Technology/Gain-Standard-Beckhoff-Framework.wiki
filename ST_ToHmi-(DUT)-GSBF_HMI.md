
<div style="margin-bottom: 12px;">
	<a href="GSBF_HMI-library" style="text-decoration:none;">⬅️ Back to GSBF_HMI Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_HMI](GSBF_HMI-library)

Source: [GSBF_HMI/POUs/5_Auxiliary/HMI/Hmi_Button/DUTs/ST_ToHmi.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_HMI/blob/main/GSBF_HMI/POUs/5_Auxiliary/HMI/Hmi_Button/DUTs/ST_ToHmi.TcDUT)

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

