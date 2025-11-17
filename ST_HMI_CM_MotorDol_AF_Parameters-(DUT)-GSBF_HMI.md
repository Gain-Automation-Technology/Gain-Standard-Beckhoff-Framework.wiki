
<div style="margin-bottom: 12px;">
	<a href="GSBF_HMI-library" style="text-decoration:none;">⬅️ Back to GSBF_HMI Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_HMI](GSBF_HMI-library)

Source: [GSBF_HMI/POUs/4_Control_Modules/HMI_CM_MotorDol_AF/DUT/ST_HMI_CM_MotorDol_AF_Parameters.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_HMI/blob/main/GSBF_HMI/POUs/4_Control_Modules/HMI_CM_MotorDol_AF/DUT/ST_HMI_CM_MotorDol_AF_Parameters.TcDUT)

# ST_HMI_CM_MotorDol_AF_Parameters (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_HMI_CM_MotorDol_AF_Parameters {
        LREAL fReqPosition
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_HMI_CM_MotorDol_AF_Parameters structClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `fReqPosition` |`LREAL`| `` | Parameters from HMI; Position for position move |

## Declaration

```st
TYPE ST_HMI_CM_MotorDol_AF_Parameters :
STRUCT
	// Parameters from HMI
	fReqPosition		: LREAL;	// Position for position move
END_STRUCT
END_TYPE
```

