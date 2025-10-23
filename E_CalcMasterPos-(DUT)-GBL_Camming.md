
<div style="margin-bottom: 12px;">
	<a href="GBL_Camming-library" style="text-decoration:none;">⬅️ Back to GBL_Camming Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GBL_Camming](GBL_Camming-library)

Source: [GBL_Camming/POUs/5_Auxiliary/NC functions/E_CalcMasterPos.TcDUT](https://github.com/Gain-Automation-Technology/GBL_Camming/blob/main/GBL_Camming/POUs/5_Auxiliary/NC%20functions/E_CalcMasterPos.TcDUT)

# E_CalcMasterPos (ENUM)

## Structure

```mermaid
classDiagram
    class E_CalcMasterPos {
        &lt;&lt;enumeration&gt;&gt;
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

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `SETUP_CAMTABLE` |``| `0` |  |
| `READ_CAMTABLE` |``| `10` |  |
| `WAIT_FOR_READREQUEST` |``| `20` |  |
| `FIND_MASTER_POSITION` |``| `100` |  |
| `READY` |``| `c_nSeqReady` |  |
| `ERROR` |``| `c_nSeqError` |  |

## Declaration

```st
{attribute &#39;qualified_only&#39;}
{attribute &#39;strict&#39;}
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

