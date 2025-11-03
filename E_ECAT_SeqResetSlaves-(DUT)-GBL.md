
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Ethercat/EtherCat_Diagnostics/DUTs/E_ECAT_SeqResetSlaves.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Ethercat/EtherCat_Diagnostics/DUTs/E_ECAT_SeqResetSlaves.TcDUT)

# E_ECAT_SeqResetSlaves (ENUM)

## Structure

```mermaid
classDiagram
    class E_ECAT_SeqResetSlaves {
        &lt;&lt;enumeration&gt;&gt;
        INIT
        START
        CHANGETOINIT
        CHANGETOINITWAIT
        CHANGETOOP
        CHANGETOOPWAIT
        NEXTSLAVE
        RDY
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_ECAT_SeqResetSlaves enumClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `INIT` |``| `` |  |
| `START` |``| `` |  |
| `CHANGETOINIT` |``| `` |  |
| `CHANGETOINITWAIT` |``| `` |  |
| `CHANGETOOP` |``| `` |  |
| `CHANGETOOPWAIT` |``| `` |  |
| `NEXTSLAVE` |``| `` |  |
| `RDY` |``| `` |  |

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

