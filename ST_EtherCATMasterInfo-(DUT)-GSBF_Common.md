
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Ethercat/_DUTs/ST_EtherCATMasterInfo.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Ethercat/_DUTs/ST_EtherCATMasterInfo.TcDUT)

# ST_EtherCATMasterInfo (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_EtherCATMasterInfo {
        BOOL AllOk
        ARRAY[0..10] OF ST_EtherCATMasterSlaveInfo Slave
        ST_EtherCATMasterSlaveInfo Master
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_EtherCATMasterInfo structClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `AllOk` |`BOOL`| `` |  |
| `Slave` |[ARRAY[0..10] OF ST_EtherCATMasterSlaveInfo](ST_EtherCATMasterSlaveInfo-%28DUT%29-GSBF_Common)| `` |  |
| `Master` |[ST_EtherCATMasterSlaveInfo](ST_EtherCATMasterSlaveInfo-%28DUT%29-GSBF_Common)| `` |  |

## Declaration

```st
TYPE ST_EtherCATMasterInfo :
STRUCT
	AllOk		: BOOL;
	{warning 'MMK TODO: add parameter list in library later Param_EtherCatDiagnostics.MaxNumberOfEtherCatSlave}
	Slave		: ARRAY[0..10] OF ST_EtherCATMasterSlaveInfo;
	Master		: ST_EtherCATMasterSlaveInfo;
END_STRUCT
END_TYPE
```

