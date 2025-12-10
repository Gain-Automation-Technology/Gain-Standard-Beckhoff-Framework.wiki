
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Ethercat/_DUTs/ST_DeviceInfo.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Ethercat/_DUTs/ST_DeviceInfo.TcDUT)

# ST_DeviceInfo (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_DeviceInfo {
        UDINT nDeviceId
        T_AmsNetID stNetId
        T_MaxString sName
        IODEVICETYPES eDeviceType
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_DeviceInfo structClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `nDeviceId` |`UDINT`| `` |  |
| `stNetId` |`T_AmsNetID`| `` |  |
| `sName` |`T_MaxString`| `` |  |
| `eDeviceType` |`IODEVICETYPES`| `` |  |

## Declaration

```st
TYPE ST_DeviceInfo :
STRUCT
	nDeviceId	: UDINT;			(* Twincat device Id of the EtherCat master *)
	stNetId		: T_AmsNetID;		(* NetId of the EtherCat master *)
	sName		: T_MaxString;		(* Name OF the EtherCat master *)
	eDeviceType	: IODEVICETYPES;	(* EtherCat master type *)
END_STRUCT
END_TYPE
```

