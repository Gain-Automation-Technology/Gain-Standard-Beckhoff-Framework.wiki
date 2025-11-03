
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Lenze_i5xx/_DUTs/ReadWrite parameters at drive/ST_CM_MotorVFD_Lenze_i5xx_Comm_PlcToDrive.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Lenze_i5xx/_DUTs/ReadWrite%20parameters%20at%20drive/ST_CM_MotorVFD_Lenze_i5xx_Comm_PlcToDrive.TcDUT)

# ST_CM_MotorVFD_Lenze_i5xx_Comm_PlcToDrive (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_CM_MotorVFD_Lenze_i5xx_Comm_PlcToDrive {
        WORD nControlWord
        WORD nTargetVelo
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_CM_MotorVFD_Lenze_i5xx_Comm_PlcToDrive structClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `nControlWord` |`WORD`| `` | NetWordIN1 |
| `nTargetVelo` |`WORD`| `` | Motor speed setpoint |

## Declaration

```st
(* Struct for communication from PLC to Drive of Lenze i5xx VFD *)
TYPE ST_CM_MotorVFD_Lenze_i5xx_Comm_PlcToDrive :
STRUCT
	nControlWord	:  WORD;	// NetWordIN1
	nTargetVelo		:  WORD;	// Motor speed setpoint
END_STRUCT
END_TYPE
```

