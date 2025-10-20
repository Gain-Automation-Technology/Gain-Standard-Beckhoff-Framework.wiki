
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Ethercat/EtherCat_Diagnostics/DUTs/E_ECAT_SeqResetSlaves.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Ethercat/EtherCat_Diagnostics/DUTs/E_ECAT_SeqResetSlaves.TcDUT)

# E_ECAT_SeqResetSlaves (ALIAS)

## Enumeration

```mermaid
classDiagram
    class E_ECAT_SeqResetSlaves {
        +INIT = 
        +START = 
        +CHANGETOINIT = 
        +CHANGETOINITWAIT = 
        +CHANGETOOP = 
        +CHANGETOOPWAIT = 
        +NEXTSLAVE = 
        +RDY = 
    }
```

## Values

| Name | Value |
| ---- | ----- |
| `INIT` | `` |
| `START` | `` |
| `CHANGETOINIT` | `` |
| `CHANGETOINITWAIT` | `` |
| `CHANGETOOP` | `` |
| `CHANGETOOPWAIT` | `` |
| `NEXTSLAVE` | `` |
| `RDY` | `` |

## Declaration

```st
TYPE E_ECAT_SeqResetSlaves :
(
	INIT,
	START,
	CHANGETOINIT,
	CHANGETOINITWAIT,
	CHANGETOOP,
	CHANGETOOPWAIT,
	NEXTSLAVE,
	RDY
);
END_TYPE
```

