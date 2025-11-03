
<div style="margin-bottom: 12px;">
	<a href="GBL_HMI-library" style="text-decoration:none;">⬅️ Back to GBL_HMI Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GBL_HMI](GBL_HMI-library)

Source: [GBL_HMI/POUs/4_Control_Modules/HMI_CM_Servo/DUT/ST_HMI_CM_Servo_Parameters.TcDUT](https://github.com/Gain-Automation-Technology/GBL_HMI/blob/main/GBL_HMI/POUs/4_Control_Modules/HMI_CM_Servo/DUT/ST_HMI_CM_Servo_Parameters.TcDUT)

# ST_HMI_CM_Servo_Parameters (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_HMI_CM_Servo_Parameters {
        LREAL fReqPosition
        LREAL fReqOffset
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_HMI_CM_Servo_Parameters structClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `fReqPosition` |`LREAL`| `` | Parameters from HMI; Position for position move (bit 6,7) |
| `fReqOffset` |`LREAL`| `` | Offset for offset moves (bit 0,1,2,3) negative for negative moves !! |

## Declaration

```st
TYPE ST_HMI_CM_Servo_Parameters :
STRUCT
	// Parameters from HMI
	fReqPosition		: LREAL;	// Position for position move (bit 6,7)
	fReqOffset			: LREAL;	// Offset for offset moves (bit 0,1,2,3) negative for negative moves !!
END_STRUCT
END_TYPE
```

