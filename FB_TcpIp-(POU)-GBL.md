# FB_TcpIp (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/TcpIp/FB_TcpIp.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/TcpIp/FB_TcpIp.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [InOuts](#inouts)
- [Locals](#locals)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class FB_TcpIp {
        +i_sSrvNetId: T_AmsNetID = ''
        +i_sRemoteHost: T_IPv4Addr = '127.0.0.1'
        +i_nRemotePort: UDINT = 260
        +i_bEnable: BOOL = FALSE
        +i_tmReconnect: TIME = T#45S
        +i_tmReceiveTimeout: TIME = T#1S
        +i_tmSendTimeout: TIME = T#1S
        +q_eState: E_SocketConnectionState = eSOCKET_DISCONNECTED
        +q_nSocketHandle: t_HSOCKET
        +q_bNewDataInBuffer: BOOL
        +m_AcknowledgeNewDataInBuffer()
        +m_Main()
        +m_Send()
        +m_SendAcknowledgeReceived()
        +m_SendReset()
        +m_AddHmi(): BOOL
    }

    class FB_Base {
    }

    FB_TcpIp --|> FB_Base : extends
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: —


## Related Components

This POU uses the following components:- `E_TCP_SeqSend`- `FB_ClientServerConnection`- `FB_SocketReceive`- `FB_SocketSend`- `ST_TCP_SendVariables`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_sSrvNetId` |`T_AmsNetID`| `&#39;&#39;` | AMS ID of TwinCAT TCP IP server. Leave blank when this is the localhost. |
| `i_sRemoteHost` |`T_IPv4Addr`| `&#39;127.0.0.1&#39;` | IP address of remote server |
| `i_nRemotePort` |`UDINT`| `260` | Remote server port |
| `i_bEnable` |`BOOL`| `FALSE` | TRUE =&gt; Enable/connect, FALSE =&gt; Disable/disconnect |
| `i_tmReconnect` |`TIME`| `T#45S` | Try to reconnect after this time |
| `i_tmReceiveTimeout` |`TIME`| `T#1S` | Receive time-out. When a receive time-out occurs, the connection will be disconnected. After twice this time reconnecting is attempted at intervals of twice or three times this time. |
| `i_tmSendTimeout` |`TIME`| `T#1S` | Send time-out. |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_eState` |`E_SocketConnectionState`| `eSOCKET_DISCONNECTED` | TCP/IP connection state |
| `q_nSocketHandle` |`t_HSOCKET`| `` | Socket handle of established connection |
| `q_bNewDataInBuffer` |`BOOL`| `` | flag indicating new data is added to the buffer. Use the method &#39;m_AcknowledgeNewDataInBuffer&#39; to reset this flag. |

## InOuts

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `iq_sReceiveBuffer` |`STRING(255)`| `` | Buffer to which received data is added. Their is no overflow protection, make sure the received message will still fit in the buffer&#39;s available space. |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fbConnect` |`FB_ClientServerConnection`| `` | Create/release TCP/IP connection |
| `s_fbReceive` |`FB_SocketReceive`| `` | Receive TCP/IP data |
| `s_fbSend` |`FB_SocketSend`| `` | Send TCP/IP data |
| `s_sReceivedData` |`STRING(255)`| `` | Receiving |
| `s_eSeqTcpSend` |[E_TCP_SeqSend](E_TCP_SeqSend-%28DUT%29-GBL)| `` | Sending |
| `s_stTcpSendVariables` |[ST_TCP_SendVariables](ST_TCP_SendVariables-%28DUT%29-GBL)| `` |  |
| `s_nErrorIdConnect` |`UDINT`| `` | https://infosys.beckhoff.com/english.php?content=../content/1033/tcpipserver/html/tcpipserver_errors_overview.htm&amp;id= |
| `s_osrErrorConnect` |`R_TRIG`| `` |  |
| `s_bErrorConnect` |`BOOL`| `` |  |
| `s_nErrorIdReceive` |`UDINT`| `` | https://infosys.beckhoff.com/english.php?content=../content/1033/tcpipserver/html/TcpIpServer_Errors_Overview.htm&amp;id= |
| `s_osrErrorReceive` |`R_TRIG`| `` |  |
| `s_bErrorReceive` |`BOOL`| `` |  |
| `s_nErrorIdSend` |`UDINT`| `` |  |
| `s_tonDisconnected` |`TON`| `` |  |


## Methods

<details>
<summary><strong>_m_Receive</strong></summary>

Receive

</details>

<details>
<summary><strong>_m_Send</strong></summary>

Send

</details>

<details>
<summary><strong>m_AcknowledgeNewDataInBuffer</strong></summary>

This method resets the &#39;new data in buffer&#39; flag.
The method should be called each time the buffer is evaluated since then the
the &#39;new data in buffer&#39; flag can be used to know when the buffer should again be re-evaluated.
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
&#39;i_bRequireAcknowledgement&#39; to TRUE and query the acknowledgement using method
&#39;m_SendAcknowledgeReceived&#39;. The acknowledgment must be queried until detected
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
the parameter &#39;i_bRequireAcknowledgement&#39; set to TRUE.

</details>

<details>
<summary><strong>m_SendReset</strong></summary>

This method resets the send sequencer.
Typically call THIS METHOD in e.g. &#39;starting_auto&#39; TO ensure a clean start.
Method returns TRUE when the send sequencer is reset.

</details>

