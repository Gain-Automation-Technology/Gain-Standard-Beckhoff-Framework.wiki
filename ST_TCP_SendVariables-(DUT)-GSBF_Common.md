
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/TcpIp/_DUTs/ST_TCP_SendVariables.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/TcpIp/_DUTs/ST_TCP_SendVariables.TcDUT)

# ST_TCP_SendVariables (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_TCP_SendVariables {
        STRING(255) sDataToSend
        BOOL bRequireAcknowledgement
        BOOL bSendAcknowledgementReceived
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_TCP_SendVariables structClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `sDataToSend` |`STRING(255)`| `` | Buffer with the data to send. |
| `bRequireAcknowledgement` |`BOOL`| `` | Should the send sequenc wait untill the send acknowledge is seen by the user code. |
| `bSendAcknowledgementReceived` |`BOOL`| `` | Flag indicating the acknowledgement of the send message is received. |

## Declaration

```st
(* Struct used by FB_Tcp_Ip for sending data *)
TYPE ST_TCP_SendVariables :
STRUCT
	sDataToSend						: STRING(255); //Buffer with the data to send.
	bRequireAcknowledgement			: BOOL; //Should the send sequenc wait untill the send acknowledge is seen by the user code.
	bSendAcknowledgementReceived	: BOOL; //Flag indicating the acknowledgement of the send message is received.
END_STRUCT
END_TYPE
```

