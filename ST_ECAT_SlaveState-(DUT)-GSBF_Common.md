
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Ethercat/EtherCat_Diagnostics/DUTs/ST_ECAT_SlaveState.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Ethercat/EtherCat_Diagnostics/DUTs/ST_ECAT_SlaveState.TcDUT)

# ST_ECAT_SlaveState (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_ECAT_SlaveState {
        E_ECAT_CommState eEcState
        UINT nReserved
        UINT nReserved2
        BOOL bError
        BOOL bInvalidVPRS
        BOOL bNoCommToSlave
        BOOL bLinkError
        BOOL bMissingLink
        BOOL bUnexpectedLink
        BOOL bPortA
        BOOL bPortB
        BOOL bPortC
        BOOL bPortD
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_ECAT_SlaveState structClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `eEcState` |[E_ECAT_CommState](E_ECAT_CommState-%28DUT%29-GSBF_Common)| `` | slave state |
| `nReserved` |`UINT`| `` |  |
| `bError` |`BOOL`| `` |  |
| `bInvalidVPRS` |`BOOL`| `` |  |
| `nReserved2` |`UINT`| `` |  |
| `bNoCommToSlave` |`BOOL`| `` | link state |
| `bLinkError` |`BOOL`| `` |  |
| `bMissingLink` |`BOOL`| `` |  |
| `bUnexpectedLink` |`BOOL`| `` |  |
| `bPortA` |`BOOL`| `` |  |
| `bPortB` |`BOOL`| `` |  |
| `bPortC` |`BOOL`| `` |  |
| `bPortD` |`BOOL`| `` |  |

## Declaration

```st
TYPE ST_ECAT_SlaveState :
STRUCT
	eEcState		: E_ECAT_CommState;	// slave state
	nReserved		: UINT;
	bError			: BOOL;
	bInvalidVPRS	: BOOL;
	nReserved2		: UINT;
	bNoCommToSlave	: BOOL;		// link state
	bLinkError		: BOOL;
	bMissingLink	: BOOL;
	bUnexpectedLink	: BOOL;
	bPortA			: BOOL;
	bPortB			: BOOL;
	bPortC			: BOOL;
	bPortD			: BOOL;
END_STRUCT
END_TYPE
```

