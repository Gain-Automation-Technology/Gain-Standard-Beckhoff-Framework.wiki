
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Ethercat/_DUTs/E_EtherCATDiagManager.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Ethercat/_DUTs/E_EtherCATDiagManager.TcDUT)

# E_EtherCATDiagManager (ENUM)

## Structure

```mermaid
classDiagram
    class E_EtherCATDiagManager {
        <<enumeration>>
        Idle = c_nSeqIdle
        Start = c_nSeqStart
        Busy
        ReadAllConvMasters
        EnableMasters
        Ready = c_nSeqReady
        Error = c_nSeqError
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_EtherCATDiagManager enumClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `Idle` |``| `c_nSeqIdle` | Default idle state |
| `Start` |``| `c_nSeqStart` | First step executed after a start osr of the sequence |
| `Busy` |``| `` |  |
| `ReadAllConvMasters` |``| `` |  |
| `EnableMasters` |``| `` |  |
| `Ready` |``| `c_nSeqReady` | Default ready state |
| `Error` |``| `c_nSeqError` | Default error state |

## Declaration

```st
{attribute 'qualified_only'}
{attribute 'strict'}
{attribute 'to_string'}

TYPE E_EtherCATDiagManager :
(
	Idle 	:= c_nSeqIdle,			// Default idle state  
	Start	:= c_nSeqStart,		// First step executed after a start osr of the sequence
	Busy,
	ReadAllConvMasters,
	EnableMasters,
	Ready 	:= c_nSeqReady,		// Default ready state 
	Error 	:= c_nSeqError		// Default error state 
);
END_TYPE
```

