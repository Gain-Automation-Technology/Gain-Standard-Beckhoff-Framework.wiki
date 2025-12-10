
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Ethercat/_DUTs/ST_EtherCATMasterSlaveInfo.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Ethercat/_DUTs/ST_EtherCATMasterSlaveInfo.TcDUT)

# ST_EtherCATMasterSlaveInfo (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_EtherCATMasterSlaveInfo {
        BOOL Error
        BYTE DeviceState
        BYTE LinkState
        STRING[15] DeviceType
        STRING[31] DeviceName
        UDINT Address
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_EtherCATMasterSlaveInfo structClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `Error` |`BOOL`| `` |  |
| `DeviceState` |`BYTE`| `` |  |
| `LinkState` |`BYTE`| `` |  |
| `DeviceType` |`STRING[15]`| `` |  |
| `DeviceName` |`STRING[31]`| `` |  |
| `Address` |`UDINT`| `` |  |

## Declaration

```st
TYPE ST_EtherCATMasterSlaveInfo :
STRUCT
	Error				: BOOL;
	DeviceState			: BYTE;
	LinkState			: BYTE;
	DeviceType			: STRING[15];
	DeviceName			: STRING[31];
	Address				: UDINT;
END_STRUCT
END_TYPE
```

