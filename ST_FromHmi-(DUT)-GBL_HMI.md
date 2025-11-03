
<div style="margin-bottom: 12px;">
	<a href="GBL_HMI-library" style="text-decoration:none;">⬅️ Back to GBL_HMI Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GBL_HMI](GBL_HMI-library)

Source: [GBL_HMI/POUs/5_Auxiliary/HMI/Hmi_Button/DUTs/ST_FromHmi.TcDUT](https://github.com/Gain-Automation-Technology/GBL_HMI/blob/main/GBL_HMI/POUs/5_Auxiliary/HMI/Hmi_Button/DUTs/ST_FromHmi.TcDUT)

# ST_FromHmi (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_FromHmi {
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
    class ST_FromHmi structClass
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
TYPE ST_FromHmi :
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

