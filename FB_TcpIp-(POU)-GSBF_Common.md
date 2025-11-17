
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/TcpIp/FB_TcpIp.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/TcpIp/FB_TcpIp.TcPOU)

# FB_TcpIp (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)- [InOuts](#inouts)- [Locals](#locals)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_TcpIp {
        +m_AcknowledgeNewDataInBuffer()
        +m_Main()
        +m_Send()
        +m_SendAcknowledgeReceived()
        +m_SendReset()
        +p_sInstancePath : FB_Base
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
        +s_fbConnect : FB_ClientServerConnection
        +s_fbReceive : FB_SocketReceive
        +s_fbSend : FB_SocketSend
        +s_sReceivedData : STRING(255)
        +s_eSeqTcpSend : E_TCP_SeqSend
        +s_stTcpSendVariables : ST_TCP_SendVariables
        +s_nErrorIdConnect : UDINT
        +s_osrErrorConnect : R_TRIG
        +s_bErrorConnect : BOOL
        +s_nErrorIdReceive : UDINT
        +s_osrErrorReceive : R_TRIG
        +s_bErrorReceive : BOOL
        +s_nErrorIdSend : UDINT
        +s_tonDisconnected : TON
    }

    class FB_Base {
    }

    FB_TcpIp --|> FB_Base : extends
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| iq_sReceiveBuffer | InOut | STRING(255) | FB_TcpIp | Buffer to which received data is added. Their is no overflow protection, make sure the received message will still fit in the buffer's available space. |
| i_bEnable | Input | BOOL | FB_TcpIp | TRUE => Enable/connect, FALSE => Disable/disconnect |
| i_nRemotePort | Input | UDINT | FB_TcpIp | Remote server port |
| i_sRemoteHost | Input | T_IPv4Addr | FB_TcpIp | IP address of remote server |
| i_sSrvNetId | Input | T_AmsNetID | FB_TcpIp | AMS ID of TwinCAT TCP IP server. Leave blank when this is the localhost. |
| i_tmReceiveTimeout | Input | TIME | FB_TcpIp | Receive time-out. When a receive time-out occurs, the connection will be disconnected. After twice this time reconnecting is attempted at intervals of twice or three times this time. |
| i_tmReconnect | Input | TIME | FB_TcpIp | Try to reconnect after this time |
| i_tmSendTimeout | Input | TIME | FB_TcpIp | Send time-out. |
| m_AcknowledgeNewDataInBuffer | Method |  | FB_TcpIp | This method resets the 'new data in buffer' flag. The method should be called each time the buffer is evaluated since then the the 'new data in buffer' flag can be used to know when the buffer should again be re-evaluated. Returns TRUE when acknowledged that the method completed succesfully. |
| m_Main | Method |  | FB_TcpIp | Main method of the FB |
| m_Send | Method |  | FB_TcpIp | This method is used to send a message. When it returns true the sending of the message is initiated. Actual sending and delivering can take longer. If a delivery acknowledgment is required, set input 'i_bRequireAcknowledgement' to TRUE and query the acknowledgement using method 'm_SendAcknowledgeReceived'. The acknowledgment must be queried until detected or else the acknowledgement flag will not be reset. 	 If the method returns false, another sending request is in progress. This method must must be called until it returns true. Then the sending of this message is initiated. |
| m_SendAcknowledgeReceived | Method |  | FB_TcpIp | This method queries if an acknowledgement of the send message is already received. If so, this acknowledgement flag is automatically reset and this method returns TRUE. Note, for the acknowledgement flag to be set, the send command must be initiated with the parameter 'i_bRequireAcknowledgement' set to TRUE. |
| m_SendReset | Method |  | FB_TcpIp | This method resets the send sequencer. Typically call THIS METHOD in e.g. 'starting_auto' TO ensure a clean start. Method returns TRUE when the send sequencer is reset. |
| q_bNewDataInBuffer | Output | BOOL | FB_TcpIp | flag indicating new data is added to the buffer. Use the method 'm_AcknowledgeNewDataInBuffer' to reset this flag. |
| q_eState | Output | E_SocketConnectionState | FB_TcpIp | TCP/IP connection state |
| q_nSocketHandle | Output | t_HSOCKET | FB_TcpIp | Socket handle of established connection |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GSBF_Common)
## Inputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_sSrvNetId` | `T_AmsNetID` | AMS ID of TwinCAT TCP IP server. Leave blank when this is the localhost. |
| `i_sRemoteHost` | `T_IPv4Addr` | IP address of remote server |
| `i_nRemotePort` | `UDINT` | Remote server port |
| `i_bEnable` | `BOOL` | TRUE => Enable/connect, FALSE => Disable/disconnect |
| `i_tmReconnect` | `TIME` | Try to reconnect after this time |
| `i_tmReceiveTimeout` | `TIME` | Receive time-out. When a receive time-out occurs, the connection will be disconnected. After twice this time reconnecting is attempted at intervals of twice or three times this time. |
| `i_tmSendTimeout` | `TIME` | Send time-out. |

## Outputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `q_eState` | `E_SocketConnectionState` | TCP/IP connection state |
| `q_nSocketHandle` | `t_HSOCKET` | Socket handle of established connection |
| `q_bNewDataInBuffer` | `BOOL` | flag indicating new data is added to the buffer. Use the method 'm_AcknowledgeNewDataInBuffer' to reset this flag. |

## InOuts

| Name | Type | Description |
| ---- | ---- | ----------- |
| `iq_sReceiveBuffer` | `STRING(255)` | Buffer to which received data is added. Their is no overflow protection, make sure the received message will still fit in the buffer's available space. |

## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_fbConnect` | `FB_ClientServerConnection` | Create/release TCP/IP connection |
| `s_fbReceive` | `FB_SocketReceive` | Receive TCP/IP data |
| `s_fbSend` | `FB_SocketSend` | Send TCP/IP data |
| `s_sReceivedData` | `STRING(255)` | Receiving |
| `s_eSeqTcpSend` | [E_TCP_SeqSend](E_TCP_SeqSend-%28DUT%29-GSBF_Common) | Sending |
| `s_stTcpSendVariables` | [ST_TCP_SendVariables](ST_TCP_SendVariables-%28DUT%29-GSBF_Common) |  |
| `s_nErrorIdConnect` | `UDINT` | https://infosys.beckhoff.com/english.php?content=../content/1033/tcpipserver/html/tcpipserver_errors_overview.htm&id= |
| `s_osrErrorConnect` | `R_TRIG` |  |
| `s_bErrorConnect` | `BOOL` |  |
| `s_nErrorIdReceive` | `UDINT` | https://infosys.beckhoff.com/english.php?content=../content/1033/tcpipserver/html/TcpIpServer_Errors_Overview.htm&id= |
| `s_osrErrorReceive` | `R_TRIG` |  |
| `s_bErrorReceive` | `BOOL` |  |
| `s_nErrorIdSend` | `UDINT` |  |
| `s_tonDisconnected` | `TON` |  |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods

<details>
<summary><strong>m_AcknowledgeNewDataInBuffer</strong></summary>

This method resets the 'new data in buffer' flag.
The method should be called each time the buffer is evaluated since then the
the 'new data in buffer' flag can be used to know when the buffer should again be re-evaluated.
Returns TRUE when acknowledged that the method completed succesfully.
</details>
<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
<details>
<summary><strong>m_Send</strong></summary>

This method is used to send a message.
When it returns true the sending of the message is initiated. Actual sending and
delivering can take longer. If a delivery acknowledgment is required, set input
'i_bRequireAcknowledgement' to TRUE and query the acknowledgement using method
'm_SendAcknowledgeReceived'. The acknowledgment must be queried until detected
or else the acknowledgement flag will not be reset.
	
If the method returns false, another sending request is in progress. This method
must must be called until it returns true. Then the sending of this message is
initiated.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sDataToSend` | `STRING(255)` | INPUT |  |
| `i_bRequireAcknowledgement` | `BOOL` | INPUT |  |
</details>
<details>
<summary><strong>m_SendAcknowledgeReceived</strong></summary>

This method queries if an acknowledgement of the send message is already received.
If so, this acknowledgement flag is automatically reset and this method returns TRUE.
Note, for the acknowledgement flag to be set, the send command must be initiated with
the parameter 'i_bRequireAcknowledgement' set to TRUE.
</details>
<details>
<summary><strong>m_SendReset</strong></summary>

This method resets the send sequencer.
Typically call THIS METHOD in e.g. 'starting_auto' TO ensure a clean start.
Method returns TRUE when the send sequencer is reset.
</details>
