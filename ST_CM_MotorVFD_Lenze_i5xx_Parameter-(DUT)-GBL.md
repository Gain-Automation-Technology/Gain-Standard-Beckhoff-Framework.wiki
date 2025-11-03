
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Lenze_i5xx/_DUTs/ReadWrite parameters at drive/ST_CM_MotorVFD_Lenze_i5xx_Parameter.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Lenze_i5xx/_DUTs/ReadWrite%20parameters%20at%20drive/ST_CM_MotorVFD_Lenze_i5xx_Parameter.TcDUT)

# ST_CM_MotorVFD_Lenze_i5xx_Parameter (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_CM_MotorVFD_Lenze_i5xx_Parameter {
        STRING sName
        REAL fLocalPar
        REAL fMaxValue
        REAL fMinValue
        REAL fDrivePar
        ST_CM_MotorVFD_Lenze_i5xx_CoE_ServiceDataObject stCoE_Sdo
        UINT nScalingFactor
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_CM_MotorVFD_Lenze_i5xx_Parameter structClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `sName` |`STRING`| `` |  |
| `fLocalPar` |`REAL`| `` | Parameter value to drive / Wanted parameter value |
| `fMaxValue` |`REAL`| `` | Maximum allowed parameter value |
| `fMinValue` |`REAL`| `` | Minimum allowed parameter value |
| `fDrivePar` |`REAL`| `` | Parameter value from drive / Actual parameter value |
| `stCoE_Sdo` |[ST_CM_MotorVFD_Lenze_i5xx_CoE_ServiceDataObject](ST_CM_MotorVFD_Lenze_i5xx_CoE_ServiceDataObject-%28DUT%29-GBL)| `` | Parameter data as needed for communication with drive |
| `nScalingFactor` |`UINT`| `` | Scaling factor from fLocalPar to CoE_Sdo.nData |

## Declaration

```st
// Variables belonging to single drive parameter, including its Service Data Object. 
TYPE ST_CM_MotorVFD_Lenze_i5xx_Parameter :
STRUCT
	sName			: STRING;
	fLocalPar		: REAL;		// Parameter value to drive / Wanted parameter value
	fMaxValue		: REAL;		// Maximum allowed parameter value
	fMinValue		: REAL;		// Minimum allowed parameter value
	
	fDrivePar		: REAL;		// Parameter value from drive / Actual parameter value
	stCoE_Sdo		: ST_CM_MotorVFD_Lenze_i5xx_CoE_ServiceDataObject;	// Parameter data as needed for communication with drive
	nScalingFactor	: UINT;		// Scaling factor from fLocalPar to CoE_Sdo.nData
END_STRUCT
END_TYPE
```

