

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# FB_TcpIp (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/TcpIp/FB_TcpIp.TcPOU](GBL/POUs/5_Auxiliary/TcpIp/FB_TcpIp.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)- [InOuts](#inouts)- [Methods](#methods)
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
    }

    class FB_Base {
    }

    FB_TcpIp --|> FB_Base : extends
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_TcpIp | m_AcknowledgeNewDataInBuffer | Method | This method resets the &#39;new data in buffer&#39; flag. The method should be called each time the buffer is evaluated since then the the &#39;new data in buffer&#39; flag can be used to know when the buffer should again be re-evaluated. Returns TRUE when acknowledged that the method completed succesfully. |
| FB_TcpIp | m_Main | Method | Main method of the FB |
| FB_TcpIp | m_Send | Method | This method is used to send a message. When it returns true the sending of the message is initiated. Actual sending and delivering can take longer. If a delivery acknowledgment is required, set input &#39;i_bRequireAcknowledgement&#39; to TRUE and query the acknowledgement using method &#39;m_SendAcknowledgeReceived&#39;. The acknowledgment must be queried until detected or else the acknowledgement flag will not be reset. 	 If the method returns false, another sending request is in progress. This method must must be called until it returns true. Then the sending of this message is initiated. |
| FB_TcpIp | m_SendAcknowledgeReceived | Method | This method queries if an acknowledgement of the send message is already received. If so, this acknowledgement flag is automatically reset and this method returns TRUE. Note, for the acknowledgement flag to be set, the send command must be initiated with the parameter &#39;i_bRequireAcknowledgement&#39; set to TRUE. |
| FB_TcpIp | m_SendReset | Method | This method resets the send sequencer. Typically call THIS METHOD in e.g. &#39;starting_auto&#39; TO ensure a clean start. Method returns TRUE when the send sequencer is reset. |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_sSrvNetId` | `T_AmsNetID` | `&#39;&#39;` | AMS ID of TwinCAT TCP IP server. Leave blank when this is the localhost. |
| `i_sRemoteHost` | `T_IPv4Addr` | `&#39;127.0.0.1&#39;` | IP address of remote server |
| `i_nRemotePort` | `UDINT` | `260` | Remote server port |
| `i_bEnable` | `BOOL` | `FALSE` | TRUE =&gt; Enable/connect, FALSE =&gt; Disable/disconnect |
| `i_tmReconnect` | `TIME` | `T#45S` | Try to reconnect after this time |
| `i_tmReceiveTimeout` | `TIME` | `T#1S` | Receive time-out. When a receive time-out occurs, the connection will be disconnected. After twice this time reconnecting is attempted at intervals of twice or three times this time. |
| `i_tmSendTimeout` | `TIME` | `T#1S` | Send time-out. |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_eState` | `E_SocketConnectionState` | `eSOCKET_DISCONNECTED` | TCP/IP connection state |
| `q_nSocketHandle` | `t_HSOCKET` | `` | Socket handle of established connection |
| `q_bNewDataInBuffer` | `BOOL` | `` | flag indicating new data is added to the buffer. Use the method &#39;m_AcknowledgeNewDataInBuffer&#39; to reset this flag. |

## InOuts

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `iq_sReceiveBuffer` | `STRING(255)` | `` | Buffer to which received data is added. Their is no overflow protection, make sure the received message will still fit in the buffer&#39;s available space. |


## Methods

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
