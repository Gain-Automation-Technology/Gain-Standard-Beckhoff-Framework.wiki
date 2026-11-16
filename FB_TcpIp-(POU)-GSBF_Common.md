
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/TcpIp/FB_TcpIp.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/TcpIp/FB_TcpIp.TcPOU)


# FB_TcpIp (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [InOuts](#inouts)
- [Properties](#properties)
- [Methods](#methods)

This FunctionBlock can be used to establisch to manage (establish or remove) a client connection.<br>FB_TcpIp also gives the possibility to receive or send data from/to a remote client/server.

## Class Diagram
```mermaid
classDiagram
    class FB_TcpIp {
        +i_sSrvNetId : T_AmsNetID
        +i_sRemoteHost : T_IPv4Addr
        +i_nRemotePort : UDINT
        +i_bEnable : BOOL
        +i_tmReconnect : TIME
        +i_tmReceiveTimeout : TIME
        +i_tmSendTimeout : TIME
        +q_eState : E_SocketConnectionState
        +q_nSocketHandle : t_HSOCKET
        +q_bNewDataInBuffer : BOOL
        +iq_sReceiveBuffer : STRING(255)
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_AcknowledgeNewDataInBuffer()
        +m_Main()
        +m_Send()
        +m_SendAcknowledgeReceived()
        +m_SendReset()
    }

    class FB_Base {
    }

    FB_TcpIp --|> FB_Base : extends
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_sSrvNetId` | `T_AmsNetID` |  | AMS ID of TwinCAT TCP IP server. Leave blank when this is the localhost. |
| `i_sRemoteHost` | `T_IPv4Addr` |  | IP address of remote server |
| `i_nRemotePort` | `UDINT` |  | Remote server port |
| `i_bEnable` | `BOOL` |  | TRUE => Enable/connect, FALSE => Disable/disconnect |
| `i_tmReconnect` | `TIME` |  | Try to reconnect after this time |
| `i_tmReceiveTimeout` | `TIME` |  | Receive time-out. When a receive time-out occurs, the connection will be disconnected. After twice this time reconnecting is attempted at intervals of twice or three times this time. |
| `i_tmSendTimeout` | `TIME` |  | Send time-out. |




## Outputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `q_eState` | `E_SocketConnectionState` |  | TCP/IP connection state |
| `q_nSocketHandle` | `t_HSOCKET` |  | Socket handle of established connection |
| `q_bNewDataInBuffer` | `BOOL` |  | flag indicating new data is added to the buffer. Use the method 'm_AcknowledgeNewDataInBuffer' to reset this flag. |




## InOuts
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `iq_sReceiveBuffer` | `STRING(255)` |  | Buffer to which received data is added. Their is no overflow protection, make sure the received message will still fit in the buffer's available space. |



## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
<details>
<summary><strong>m_AcknowledgeNewDataInBuffer</strong></summary>

This method resets the 'new data in buffer' flag.<br>The method should be called each time the buffer is evaluated since then the<br>the 'new data in buffer' flag can be used to know when the buffer should again be re-evaluated.<br>Returns TRUE when acknowledged that the method completed succesfully.
</details>
<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
<details>
<summary><strong>m_Send</strong></summary>

This method is used to send a message.<br>When it returns true the sending of the message is initiated. Actual sending and<br>delivering can take longer. If a delivery acknowledgment is required, set input<br>'i_bRequireAcknowledgement' to TRUE and query the acknowledgement using method<br>'m_SendAcknowledgeReceived'. The acknowledgment must be queried until detected<br>or else the acknowledgement flag will not be reset.<br>	<br>If the method returns false, another sending request is in progress. This method<br>must must be called until it returns true. Then the sending of this message is<br>initiated.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sDataToSend` | `STRING(255)` | INPUT | Data to send |
| `i_bRequireAcknowledgement` | `BOOL` | INPUT | Require acknowledgement |
</details>
<details>
<summary><strong>m_SendAcknowledgeReceived</strong></summary>

This method queries if an acknowledgement of the send message is already received.<br>If so, this acknowledgement flag is automatically reset and this method returns TRUE.<br>Note, for the acknowledgement flag to be set, the send command must be initiated with<br>the parameter 'i_bRequireAcknowledgement' set to TRUE.
</details>
<details>
<summary><strong>m_SendReset</strong></summary>

This method resets the send sequencer.<br>Typically call THIS METHOD in e.g. 'starting_auto' TO ensure a clean start.<br>Method returns TRUE when the send sequencer is reset.
</details>
