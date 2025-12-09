
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Ethercat/_DUTs/ST_ECAT_ExcludeSlaveAlarm.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Ethercat/_DUTs/ST_ECAT_ExcludeSlaveAlarm.TcDUT)

# ST_ECAT_ExcludeSlaveAlarm (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_ECAT_ExcludeSlaveAlarm {
        UINT nECAddr
        BOOL bDisablealarm
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_ECAT_ExcludeSlaveAlarm structClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `nECAddr` |`UINT`| `` | EtherCAT Slave Addr |
| `bDisablealarm` |`BOOL`| `` |  |

## Declaration

```st
TYPE ST_ECAT_ExcludeSlaveAlarm :
STRUCT
	nECAddr			: UINT;		// EtherCAT Slave Addr
	bDisablealarm	: BOOL;
END_STRUCT
END_TYPE
```

