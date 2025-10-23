
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/TcpIp/_DUTs/E_TCP_SeqSend.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/TcpIp/_DUTs/E_TCP_SeqSend.TcDUT)

# E_TCP_SeqSend (ENUM)

## Structure

```mermaid
classDiagram
    class E_TCP_SeqSend {
        &lt;&lt;enumeration&gt;&gt;
        Init = 0,		// Init
        Start = 1,		// Start
        Ready = 10		// Ready
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_TCP_SeqSend enumClass
```

## Members

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `Init` |``| `0,		// Init` |  |
| `Start` |``| `1,		// Start` |  |
| `Ready` |``| `10		// Ready` |  |

## Declaration

```st
(* Enumeration used by FB_TcpIp, sequencer for sending data *)
{attribute &#39;qualified_only&#39;}
{attribute &#39;strict&#39;}
{attribute &#39;to_string&#39;} 
TYPE E_TCP_SeqSend :
(
	Init 	:= 0,		// Init
	Start 	:= 1,		// Start
	
	Ready 	:= 10		// Ready
);
END_TYPE
```

