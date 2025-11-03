
<div style="margin-bottom: 12px;">
	<a href="GBL_HMI-library" style="text-decoration:none;">⬅️ Back to GBL_HMI Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GBL_HMI](GBL_HMI-library)

Source: [GBL_HMI/POUs/4_Control_Modules/HMI_CM_MotorDol_AF/DUT/ST_HMI_CM_MotorDol_AF_Values.TcDUT](https://github.com/Gain-Automation-Technology/GBL_HMI/blob/main/GBL_HMI/POUs/4_Control_Modules/HMI_CM_MotorDol_AF/DUT/ST_HMI_CM_MotorDol_AF_Values.TcDUT)

# ST_HMI_CM_MotorDol_AF_Values (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_HMI_CM_MotorDol_AF_Values {
        LREAL fActualPos
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_HMI_CM_MotorDol_AF_Values structClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `fActualPos` |`LREAL`| `` | Values to HMI; Actual servo position |

## Declaration

```st
TYPE ST_HMI_CM_MotorDol_AF_Values :
STRUCT
	// Values to HMI
	fActualPos			: LREAL;	// Actual servo position
END_STRUCT
END_TYPE
```

