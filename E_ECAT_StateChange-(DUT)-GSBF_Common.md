
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Ethercat/EtherCat_DisableSlaveAlarm/DUTs/E_ECAT_StateChange.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Ethercat/EtherCat_DisableSlaveAlarm/DUTs/E_ECAT_StateChange.TcDUT)

# E_ECAT_StateChange (ENUM)

## Structure

```mermaid
classDiagram
    class E_ECAT_StateChange {
        <<enumeration>>
        SC_INIT = 0
        SC_START = 1
        SC_CHANGETOINIT = 2
        SC_CHANGETOOP = 3
        SC_ENABLEALARM = 4
        SC_DONE = 5
        SC_ERROR = 6
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_ECAT_StateChange enumClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `SC_INIT` |``| `0` |  |
| `SC_START` |``| `1` |  |
| `SC_CHANGETOINIT` |``| `2` |  |
| `SC_CHANGETOOP` |``| `3` |  |
| `SC_ENABLEALARM` |``| `4` |  |
| `SC_DONE` |``| `5` |  |
| `SC_ERROR` |``| `6` |  |

## Declaration

```st
TYPE E_ECAT_StateChange :
(
	SC_INIT			:= 0,
	SC_START		:= 1,
	SC_CHANGETOINIT	:= 2,
	SC_CHANGETOOP	:= 3,
	SC_ENABLEALARM	:= 4,
	SC_DONE			:= 5,
	SC_ERROR		:= 6
);
END_TYPE
```

