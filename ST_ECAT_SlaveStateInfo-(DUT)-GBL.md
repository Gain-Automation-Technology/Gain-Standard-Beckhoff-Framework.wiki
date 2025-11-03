
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Ethercat/EtherCat_Diagnostics/DUTs/ST_ECAT_SlaveStateInfo.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Ethercat/EtherCat_Diagnostics/DUTs/ST_ECAT_SlaveStateInfo.TcDUT)

# ST_ECAT_SlaveStateInfo (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_ECAT_SlaveStateInfo {
        DINT nIndex
        STRING sName
        STRING sType
        STRING StateAsString
        UINT nECAddr
        BOOL bDiagData
        ST_EcCrcErrorEx stPortCRCErrors
        UDINT nSumCRCErrors
        ST_ECAT_SlaveState stState
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_ECAT_SlaveStateInfo structClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `nIndex` |`DINT`| `` |  |
| `sName` |`STRING`| `` | name of slave given in System Manager |
| `sType` |`STRING`| `` | type of slave, e.g. EK1100 |
| `nECAddr` |`UINT`| `` | EtherCAT Slave Addr |
| `bDiagData` |`BOOL`| `` | DiagData in Slave State |
| `stPortCRCErrors` |`ST_EcCrcErrorEx`| `` | Slave CRC-Errors, separate for each Port |
| `nSumCRCErrors` |`UDINT`| `` | Slave CRC-Errors, sum of all Ports |
| `stState` |[ST_ECAT_SlaveState](ST_ECAT_SlaveState-%28DUT%29-GBL)| `` | EtherCAT State and Link state |
| `StateAsString` |`STRING`| `` | Current state as string |

## Declaration

```st
TYPE ST_ECAT_SlaveStateInfo :
STRUCT
	nIndex			: DINT;
	sName			: STRING;			// name of slave given in System Manager
	sType			: STRING;			// type of slave, e.g. EK1100
	nECAddr			: UINT;				// EtherCAT Slave Addr
	bDiagData		: BOOL;				// DiagData in Slave State
	stPortCRCErrors	: ST_EcCrcErrorEx;	// Slave CRC-Errors, separate for each Port
	nSumCRCErrors	: UDINT;			// Slave CRC-Errors, sum of all Ports
	stState			: ST_ECAT_SlaveState;	// EtherCAT State and Link state
	StateAsString	: STRING;			// Current state as string
END_STRUCT
END_TYPE
```

