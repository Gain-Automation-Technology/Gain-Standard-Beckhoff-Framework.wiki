
<div style="margin-bottom: 12px;">
	<a href="GBL_XTS-library" style="text-decoration:none;">⬅️ Back to GBL_XTS Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GBL_XTS](GBL_XTS-library)

Source: [GBL_XTS/POUs/5_Auxiliary/XTS/XTS_Station/DUTs/ST_FB_XTS_Station_Base_Config.TcDUT](https://github.com/Gain-Automation-Technology/GBL_XTS/blob/main/GBL_XTS/POUs/5_Auxiliary/XTS/XTS_Station/DUTs/ST_FB_XTS_Station_Base_Config.TcDUT)

# ST_FB_XTS_Station_Base_Config (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_FB_XTS_Station_Base_Config {
        INT nStationNr
        LREAL fBasePosition
        LREAL fStartTransportArea
        LREAL fEndTransportArea
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_FB_XTS_Station_Base_Config structClass
```

## Members

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `nStationNr` |`INT`| `` |  |
| `fBasePosition` |`LREAL`| `` |  |
| `fStartTransportArea` |`LREAL`| `` |  |
| `fEndTransportArea` |`LREAL`| `` |  |

## Declaration

```st
TYPE ST_FB_XTS_Station_Base_Config :
STRUCT
	nStationNr		: INT;
	fBasePosition 	: LREAL;
	
	fStartTransportArea		: LREAL;
	fEndTransportArea 		: LREAL;
END_STRUCT
END_TYPE
```

