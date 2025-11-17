
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Ethercat/EtherCat_Diagnostics/DUTs/E_ECAT_CommState.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Ethercat/EtherCat_Diagnostics/DUTs/E_ECAT_CommState.TcDUT)

# E_ECAT_CommState (ENUM)

## Structure

```mermaid
classDiagram
    class E_ECAT_CommState {
        <<enumeration>>
        eEcState_UNDEFINED = 0
        eEcState_INIT = 1
        eEcState_PREOP = 2
        eEcState_BOOT = 3
        eEcState_SAFEOP = 4
        eEcState_OP = 8
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_ECAT_CommState enumClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `eEcState_UNDEFINED` |``| `0` |  |
| `eEcState_INIT` |``| `1` |  |
| `eEcState_PREOP` |``| `2` |  |
| `eEcState_BOOT` |``| `3` |  |
| `eEcState_SAFEOP` |``| `4` |  |
| `eEcState_OP` |``| `8` |  |

## Declaration

```st
TYPE E_ECAT_CommState :
(
	eEcState_UNDEFINED	:= 0,
	eEcState_INIT 		:= 1,
	eEcState_PREOP		:= 2,
	eEcState_BOOT		:= 3,
	eEcState_SAFEOP		:= 4,
	eEcState_OP			:= 8
);
END_TYPE
```

