
<div style="margin-bottom: 12px;">
	<a href="GSBF_HMI-library" style="text-decoration:none;">⬅️ Back to GSBF_HMI Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_HMI](GSBF_HMI-library)

Source: [GSBF_HMI/POUs/5_Auxiliary/HMI/Hmi_Button/DUTs/ST_HmiButtonFromHmi.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_HMI/blob/main/GSBF_HMI/POUs/5_Auxiliary/HMI/Hmi_Button/DUTs/ST_HmiButtonFromHmi.TcDUT)

# ST_HmiButtonFromHmi (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_HmiButtonFromHmi {
        BOOL bPressed
        BOOL bSpare1
        BOOL bSpare2
        BOOL bSpare3
        BOOL bSpare4
        BOOL bSpare5
        BOOL bSpare6
        BOOL bSpare7
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_HmiButtonFromHmi structClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `bPressed` |`BOOL`| `` |  |
| `bSpare1` |`BOOL`| `` |  |
| `bSpare2` |`BOOL`| `` |  |
| `bSpare3` |`BOOL`| `` |  |
| `bSpare4` |`BOOL`| `` |  |
| `bSpare5` |`BOOL`| `` |  |
| `bSpare6` |`BOOL`| `` |  |
| `bSpare7` |`BOOL`| `` |  |

## Declaration

```st
TYPE ST_HmiButtonFromHmi :
STRUCT
	bPressed	: BOOL;
	bSpare1		: BOOL;
	bSpare2		: BOOL;
	bSpare3		: BOOL;
	bSpare4		: BOOL;
	bSpare5		: BOOL;
	bSpare6		: BOOL;
	bSpare7		: BOOL;	
END_STRUCT
END_TYPE
```

