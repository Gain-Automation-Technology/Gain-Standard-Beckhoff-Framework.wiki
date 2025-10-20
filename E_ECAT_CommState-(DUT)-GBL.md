
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Ethercat/EtherCat_Diagnostics/DUTs/E_ECAT_CommState.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Ethercat/EtherCat_Diagnostics/DUTs/E_ECAT_CommState.TcDUT)

# E_ECAT_CommState (ALIAS)

## Enumeration

```mermaid
classDiagram
    class E_ECAT_CommState {
        +eEcState_UNDEFINED = 0
        +eEcState_INIT = 1
        +eEcState_PREOP = 2
        +eEcState_BOOT = 3
        +eEcState_SAFEOP = 4
        +eEcState_OP = 8
    }
```

## Values

| Name | Value |
| ---- | ----- |
| `eEcState_UNDEFINED` | `0` |
| `eEcState_INIT` | `1` |
| `eEcState_PREOP` | `2` |
| `eEcState_BOOT` | `3` |
| `eEcState_SAFEOP` | `4` |
| `eEcState_OP` | `8` |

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

