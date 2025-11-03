
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Ethercat/EtherCat_Diagnostics/DUTs/ST_ECAT_TopologyData.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Ethercat/EtherCat_Diagnostics/DUTs/ST_ECAT_TopologyData.TcDUT)

# ST_ECAT_TopologyData (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_ECAT_TopologyData {
        UINT iOwnPhysicalAddr
        UINT iOwnAutoIncAddr
        ST_ECAT_PortAddr stPhysicalAddr
        ST_ECAT_PortAddr stAutoIncAddr
        ARRAY[0..2] OF UDINT iPortDelay
        ARRAY[0..7] OF UDINT iReserved
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_ECAT_TopologyData structClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `iOwnPhysicalAddr` |`UINT`| `` |  |
| `iOwnAutoIncAddr` |`UINT`| `` |  |
| `stPhysicalAddr` |[ST_ECAT_PortAddr](ST_ECAT_PortAddr-%28DUT%29-GBL)| `` |  |
| `stAutoIncAddr` |[ST_ECAT_PortAddr](ST_ECAT_PortAddr-%28DUT%29-GBL)| `` |  |
| `iPortDelay` |`ARRAY[0..2] OF UDINT`| `` | EC_AD, EC_DB, EC_BC |
| `iReserved` |`ARRAY[0..7] OF UDINT`| `` |  |

## Declaration

```st
TYPE ST_ECAT_TopologyData :
STRUCT
	iOwnPhysicalAddr	: UINT;
	iOwnAutoIncAddr		: UINT;
	stPhysicalAddr		: ST_ECAT_PortAddr;
	stAutoIncAddr		: ST_ECAT_PortAddr;
	iPortDelay			: ARRAY[0..2] OF UDINT;	// EC_AD, EC_DB, EC_BC
	iReserved			: ARRAY[0..7] OF UDINT;
END_STRUCT
END_TYPE
```

