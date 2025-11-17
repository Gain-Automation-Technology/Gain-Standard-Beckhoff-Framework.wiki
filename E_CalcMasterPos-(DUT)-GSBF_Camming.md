
<div style="margin-bottom: 12px;">
	<a href="GSBF_Camming-library" style="text-decoration:none;">⬅️ Back to GSBF_Camming Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_Camming](GSBF_Camming-library)

Source: [GSBF_Camming/POUs/5_Auxiliary/NC functions/E_CalcMasterPos.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Camming/blob/main/GSBF_Camming/POUs/5_Auxiliary/NC%20functions/E_CalcMasterPos.TcDUT)

# E_CalcMasterPos (ENUM)

## Structure

```mermaid
classDiagram
    class E_CalcMasterPos {
        <<enumeration>>
        SETUP_CAMTABLE = 0
        READ_CAMTABLE = 10
        WAIT_FOR_READREQUEST = 20
        FIND_MASTER_POSITION = 100
        READY = c_nSeqReady
        ERROR = c_nSeqError
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_CalcMasterPos enumClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `SETUP_CAMTABLE` |``| `0` |  |
| `READ_CAMTABLE` |``| `10` |  |
| `WAIT_FOR_READREQUEST` |``| `20` |  |
| `FIND_MASTER_POSITION` |``| `100` |  |
| `READY` |``| `c_nSeqReady` |  |
| `ERROR` |``| `c_nSeqError` |  |

## Declaration

```st
{attribute 'qualified_only'}
{attribute 'strict'}
TYPE E_CalcMasterPos :
(
	SETUP_CAMTABLE			:= 0,
	READ_CAMTABLE			:= 10,
	WAIT_FOR_READREQUEST	:= 20,
	FIND_MASTER_POSITION	:= 100,
	READY					:= c_nSeqReady,
	ERROR					:= c_nSeqError
);
END_TYPE
```

