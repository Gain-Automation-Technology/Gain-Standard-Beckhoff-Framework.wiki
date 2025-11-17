
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/TcpIp/_DUTs/E_TCP_SeqSend.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/TcpIp/_DUTs/E_TCP_SeqSend.TcDUT)

# E_TCP_SeqSend (ENUM)

## Structure

```mermaid
classDiagram
    class E_TCP_SeqSend {
        <<enumeration>>
        Init = 0
        Start = 1
        Ready = 10
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_TCP_SeqSend enumClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `Init` |``| `0` | Init |
| `Start` |``| `1` | Start |
| `Ready` |``| `10` | Ready |

## Declaration

```st
(* Enumeration used by FB_TcpIp, sequencer for sending data *)
{attribute 'qualified_only'}
{attribute 'strict'}
{attribute 'to_string'} 
TYPE E_TCP_SeqSend :
(
	Init 	:= 0,		// Init
	Start 	:= 1,		// Start
	
	Ready 	:= 10		// Ready
);
END_TYPE
```

