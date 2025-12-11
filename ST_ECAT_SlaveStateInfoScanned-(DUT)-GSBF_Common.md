
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Ethercat/EtherCat_Diagnostics/DUTs/ST_ECAT_SlaveStateInfoScanned.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Ethercat/EtherCat_Diagnostics/DUTs/ST_ECAT_SlaveStateInfoScanned.TcDUT)

# ST_ECAT_SlaveStateInfoScanned (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_ECAT_SlaveStateInfoScanned {
        DINT nIndex
        STRING sName
        STRING sType
        UINT nECAddr
        BOOL bDifferentName
        BOOL bDifferentType
        BOOL bDifferentAddr
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_ECAT_SlaveStateInfoScanned structClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `nIndex` |`DINT`| `` |  |
| `sName` |`STRING`| `` | name of slave given in System Manager |
| `sType` |`STRING`| `` | type of slave, e.g. EK1100 |
| `nECAddr` |`UINT`| `` | EtherCAT Slave Addr |
| `bDifferentName` |`BOOL`| `` | Name of Scanned configuration differs from Configured configuration |
| `bDifferentType` |`BOOL`| `` | Type Of Scanned configuration differs from Configured configuration |
| `bDifferentAddr` |`BOOL`| `` | EcAddress of Scanned configuration differs from Configured configuration |

## Declaration

```st
TYPE ST_ECAT_SlaveStateInfoScanned :
STRUCT
	nIndex			: DINT;
	sName			: STRING;	// name of slave given in System Manager
	sType			: STRING;	// type of slave, e.g. EK1100
	nECAddr			: UINT;		// EtherCAT Slave Addr
	bDifferentName	: BOOL;		// Name of Scanned configuration differs from Configured configuration
	bDifferentType	: BOOL;		// Type Of Scanned configuration differs from Configured configuration
	bDifferentAddr	: BOOL;		// EcAddress of Scanned configuration differs from Configured configuration
END_STRUCT
END_TYPE
```

