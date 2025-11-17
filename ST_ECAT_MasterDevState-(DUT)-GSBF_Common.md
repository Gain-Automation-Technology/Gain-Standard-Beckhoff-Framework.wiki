
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Ethercat/EtherCat_Diagnostics/DUTs/ST_ECAT_MasterDevState.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Ethercat/EtherCat_Diagnostics/DUTs/ST_ECAT_MasterDevState.TcDUT)

# ST_ECAT_MasterDevState (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_ECAT_MasterDevState {
        E_ECAT_CommState eEcState
        ARRAY[0..2] OF UINT nReserved
        BOOL bLinkError
        BOOL bResetRequired
        BOOL bMissFrmRedMode
        BOOL bWatchdogTriggerd
        BOOL bDriverNotFound
        BOOL bResetActive
        BOOL bAtLeastOneNotInOp
        BOOL bDcNotInSync
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_ECAT_MasterDevState structClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `eEcState` |[E_ECAT_CommState](E_ECAT_CommState-%28DUT%29-GSBF_Common)| `` |  |
| `nReserved` |`ARRAY[0..2] OF UINT`| `` |  |
| `bLinkError` |`BOOL`| `` |  |
| `bResetRequired` |`BOOL`| `` |  |
| `bMissFrmRedMode` |`BOOL`| `` |  |
| `bWatchdogTriggerd` |`BOOL`| `` |  |
| `bDriverNotFound` |`BOOL`| `` |  |
| `bResetActive` |`BOOL`| `` |  |
| `bAtLeastOneNotInOp` |`BOOL`| `` |  |
| `bDcNotInSync` |`BOOL`| `` |  |

## Declaration

```st
TYPE ST_ECAT_MasterDevState :
STRUCT
	eEcState			: E_ECAT_CommState;
	nReserved			: ARRAY[0..2] OF UINT;
	bLinkError			: BOOL;
	bResetRequired		: BOOL;
	bMissFrmRedMode		: BOOL;
	bWatchdogTriggerd	: BOOL;
	bDriverNotFound		: BOOL;
	bResetActive		: BOOL;
	bAtLeastOneNotInOp	: BOOL;
	bDcNotInSync		: BOOL;
END_STRUCT
END_TYPE
```

