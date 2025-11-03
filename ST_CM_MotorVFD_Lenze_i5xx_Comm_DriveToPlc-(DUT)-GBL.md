
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Lenze_i5xx/_DUTs/ReadWrite parameters at drive/ST_CM_MotorVFD_Lenze_i5xx_Comm_DriveToPlc.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Lenze_i5xx/_DUTs/ReadWrite%20parameters%20at%20drive/ST_CM_MotorVFD_Lenze_i5xx_Comm_DriveToPlc.TcDUT)

# ST_CM_MotorVFD_Lenze_i5xx_Comm_DriveToPlc (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_CM_MotorVFD_Lenze_i5xx_Comm_DriveToPlc {
        WORD nStatusWord
        WORD nActVelo
        E_CM_MotorVFD_Lenze_i5xx_ErrorList eErrorCode
        AMSADDR stAdsAddr
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_CM_MotorVFD_Lenze_i5xx_Comm_DriveToPlc structClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `nStatusWord` |`WORD`| `` | NetWordOUT1 |
| `nActVelo` |`WORD`| `` | Motor Speed |
| `eErrorCode` |[E_CM_MotorVFD_Lenze_i5xx_ErrorList](E_CM_MotorVFD_Lenze_i5xx_ErrorList-%28DUT%29-GBL)| `` | Error Code |
| `stAdsAddr` |`AMSADDR`| `` | Ads address of Freq. Drive, link to InfoData.AdsAddr |

## Declaration

```st
(* Struct for communication from Drive to PLC of Lenze i5xx VFD *)
TYPE ST_CM_MotorVFD_Lenze_i5xx_Comm_DriveToPlc :
STRUCT
	nStatusWord 	: WORD;			// NetWordOUT1
	nActVelo		: WORD;			// Motor Speed
	eErrorCode 		: E_CM_MotorVFD_Lenze_i5xx_ErrorList;	// Error Code
	stAdsAddr		: AMSADDR;		// Ads address of Freq. Drive, link to InfoData.AdsAddr
END_STRUCT
END_TYPE
```

