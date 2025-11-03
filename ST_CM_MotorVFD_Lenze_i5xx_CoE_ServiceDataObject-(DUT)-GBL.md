
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Lenze_i5xx/_DUTs/ReadWrite parameters at drive/ST_CM_MotorVFD_Lenze_i5xx_CoE_ServiceDataObject.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Lenze_i5xx/_DUTs/ReadWrite%20parameters%20at%20drive/ST_CM_MotorVFD_Lenze_i5xx_CoE_ServiceDataObject.TcDUT)

# ST_CM_MotorVFD_Lenze_i5xx_CoE_ServiceDataObject (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_CM_MotorVFD_Lenze_i5xx_CoE_ServiceDataObject {
        WORD nCode
        BYTE nSubcode
        BYTE nSize
        DINT nData
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_CM_MotorVFD_Lenze_i5xx_CoE_ServiceDataObject structClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `nCode` |`WORD`| `` | Parameter number in drive |
| `nSubcode` |`BYTE`| `` | Parameter sub-number in drive |
| `nSize` |`BYTE`| `` | Size of the parameter value in number of bytes |
| `nData` |`DINT`| `` | The value of the parameter |

## Declaration

```st
// CANopen over EtherCAT - Service Data Object, data size is limited to DINT 
TYPE ST_CM_MotorVFD_Lenze_i5xx_CoE_ServiceDataObject :
STRUCT
	nCode		: WORD;	// Parameter number in drive
	nSubcode	: BYTE;	// Parameter sub-number in drive
	nSize		: BYTE;	// Size of the parameter value in number of bytes
	nData		: DINT;	// The value of the parameter
END_STRUCT
END_TYPE
```

