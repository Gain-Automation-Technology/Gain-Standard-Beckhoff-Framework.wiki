[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_TcpIp (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/5_Auxiliary/TcpIp/FB_TcpIp.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/TcpIp/FB_TcpIp.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `i_sSrvNetId` | Input | `T_AmsNetID` | | AMS ID of TwinCAT TCP IP server. Leave blank when this is the localhost. |
| `i_sRemoteHost` | Input | `T_IPv4Addr` | | IP address of remote server |
| `i_nRemotePort` | Input | `UDINT` | | Remote server port |
| `i_bEnable` | Input | `BOOL` | | TRUE => Enable/connect, FALSE => Disable/disconnect |
| `i_tmReconnect` | Input | `TIME` | | Try to reconnect after this time |
| `i_tmReceiveTimeout` | Input | `TIME` | | Receive time-out. When a receive time-out occurs, the connection will be disconnected. After twice this time reconnecting is attempted at intervals of twice or three times this time. |
| `i_tmSendTimeout` | Input | `TIME` | | Send time-out. |
| `q_eState` | Output | `E_SocketConnectionState` | | TCP/IP connection state |
| `q_nSocketHandle` | Output | `t_HSOCKET` | | Socket handle of established connection |
| `q_bNewDataInBuffer` | Output | `BOOL` | | flag indicating new data is added to the buffer. Use the method 'm_AcknowledgeNewDataInBuffer' to reset this flag. |
| `iq_sReceiveBuffer` | InOut | `STRING(255)` | | Buffer to which received data is added. Their is no overflow protection, make sure the received message will still fit in the buffer's available space. |
| `m_AcknowledgeNewDataInBuffer` | Method | `` | | This method resets the 'new data in buffer' flag.
The method should be called each time the buffer is evaluated since then the
the 'new data in buffer' flag can be used to know when the buffer should again be re-evaluated.
Returns TRUE when acknowledged that the method completed succesfully. |
| `m_Main` | Method | `` | | Main method of the FB |
| `m_Send` | Method | `` | | This method is used to send a message.
When it returns true the sending of the message is initiated. Actual sending and
delivering can take longer. If a delivery acknowledgment is required, set input
'i_bRequireAcknowledgement' to TRUE and query the acknowledgement using method
'm_SendAcknowledgeReceived'. The acknowledgment must be queried until detected
or else the acknowledgement flag will not be reset.
	
If the method returns false, another sending request is in progress. This method
must must be called until it returns true. Then the sending of this message is
initiated. |
| `m_SendAcknowledgeReceived` | Method | `` | | This method queries if an acknowledgement of the send message is already received.
If so, this acknowledgement flag is automatically reset and this method returns TRUE.
Note, for the acknowledgement flag to be set, the send command must be initiated with
the parameter 'i_bRequireAcknowledgement' set to TRUE. |
| `m_SendReset` | Method | `` | | This method resets the send sequencer.
Typically call THIS METHOD in e.g. 'starting_auto' TO ensure a clean start.
Method returns TRUE when the send sequencer is reset. |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Description

This FunctionBlock can be used to establisch to manage (establish or remove) a client connection.
FB_TcpIp also gives the possibility to receive or send data from/to a remote client/server.

## Declaration

```st
(* This FunctionBlock can be used to establisch to manage (establish or remove) a client connection.
FB_TcpIp also gives the possibility to receive or send data from/to a remote client/server.
*)
FUNCTION_BLOCK FB_TcpIp EXTENDS FB_Base
VAR_INPUT
	i_sSrvNetId			: T_AmsNetID 	:= '';	//AMS ID of TwinCAT TCP IP server. Leave blank when this is the localhost.
	i_sRemoteHost		: T_IPv4Addr 	:= '127.0.0.1';	//IP address of remote server
	i_nRemotePort		: UDINT			:= 260;	//Remote server port
	i_bEnable			: BOOL			:= FALSE;	//TRUE => Enable/connect, FALSE => Disable/disconnect
	i_tmReconnect		: TIME 			:= T#45S;	//Try to reconnect after this time
	i_tmReceiveTimeout	: TIME			:= T#1S;	//Receive time-out. When a receive time-out occurs, the connection will be disconnected. After twice this time reconnecting is attempted at intervals of twice or three times this time.
	i_tmSendTimeout		: TIME			:= T#1S;	//Send time-out.
END_VAR
VAR_OUTPUT
	q_eState			: E_SocketConnectionState := eSOCKET_DISCONNECTED;	//TCP/IP connection state
	q_nSocketHandle		: t_HSOCKET;	//Socket handle of established connection
	
	q_bNewDataInBuffer	: BOOL;	//flag indicating new data is added to the buffer. Use the method 'm_AcknowledgeNewDataInBuffer' to reset this flag.
END_VAR
VAR_IN_OUT
	iq_sReceiveBuffer	: STRING(255); //Buffer to which received data is added. Their is no overflow protection, make sure the received message will still fit in the buffer's available space.
END_VAR
VAR
	//TCP IP connection blocks
	s_fbConnect 		: FB_ClientServerConnection; //Create/release TCP/IP connection
	s_fbReceive			: FB_SocketReceive; //Receive TCP/IP data
	s_fbSend			: FB_SocketSend; //Send TCP/IP data
	
	//Receiving
	s_sReceivedData			: STRING(255);
	
	//Sending
	s_eSeqTcpSend			: E_TCP_SeqSend;
	s_stTcpSendVariables	: ST_TCP_SendVariables;

	//Error handling
	s_nErrorIdConnect	: UDINT; //https://infosys.beckhoff.com/english.php?content=../content/1033/tcpipserver/html/tcpipserver_errors_overview.htm&id=
	s_osrErrorConnect	: R_TRIG;
	s_bErrorConnect		: BOOL;
	
	s_nErrorIdReceive	: UDINT; //https://infosys.beckhoff.com/english.php?content=../content/1033/tcpipserver/html/TcpIpServer_Errors_Overview.htm&id=
	s_osrErrorReceive	: R_TRIG;
	s_bErrorReceive		: BOOL;
	
	s_nErrorIdSend		: UDINT;
	
	s_tonDisconnected	: TON;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_sSrvNetId` | `T_AmsNetID` | `''` | AMS ID of TwinCAT TCP IP server. Leave blank when this is the localhost. |
| `i_sRemoteHost` | `T_IPv4Addr` | `'127.0.0.1'` | IP address of remote server |
| `i_nRemotePort` | `UDINT` | `260` | Remote server port |
| `i_bEnable` | `BOOL` | `FALSE` | TRUE => Enable/connect, FALSE => Disable/disconnect |
| `i_tmReconnect` | `TIME` | `T#45S` | Try to reconnect after this time |
| `i_tmReceiveTimeout` | `TIME` | `T#1S` | Receive time-out. When a receive time-out occurs, the connection will be disconnected. After twice this time reconnecting is attempted at intervals of twice or three times this time. |
| `i_tmSendTimeout` | `TIME` | `T#1S` | Send time-out. |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_eState` | `E_SocketConnectionState` | `eSOCKET_DISCONNECTED` | TCP/IP connection state |
| `q_nSocketHandle` | `t_HSOCKET` | `` | Socket handle of established connection |
| `q_bNewDataInBuffer` | `BOOL` | `` | flag indicating new data is added to the buffer. Use the method 'm_AcknowledgeNewDataInBuffer' to reset this flag. |

## InOuts

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `iq_sReceiveBuffer` | `STRING(255)` | `` | Buffer to which received data is added. Their is no overflow protection, make sure the received message will still fit in the buffer's available space. |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fbConnect` | `FB_ClientServerConnection` | `` | Create/release TCP/IP connection |
| `s_fbReceive` | `FB_SocketReceive` | `` | Receive TCP/IP data |
| `s_fbSend` | `FB_SocketSend` | `` | Send TCP/IP data |
| `s_sReceivedData` | `STRING(255)` | `` | Receiving |
| `s_eSeqTcpSend` | [E_TCP_SeqSend](E_TCP_SeqSend-%28DUT%29-GSBF_Common) | `` | Sending |
| `s_stTcpSendVariables` | [ST_TCP_SendVariables](ST_TCP_SendVariables-%28DUT%29-GSBF_Common) | `` |  |
| `s_nErrorIdConnect` | `UDINT` | `` | https://infosys.beckhoff.com/english.php?content=../content/1033/tcpipserver/html/tcpipserver_errors_overview.htm&id= |
| `s_osrErrorConnect` | `R_TRIG` | `` |  |
| `s_bErrorConnect` | `BOOL` | `` |  |
| `s_nErrorIdReceive` | `UDINT` | `` | https://infosys.beckhoff.com/english.php?content=../content/1033/tcpipserver/html/TcpIpServer_Errors_Overview.htm&id= |
| `s_osrErrorReceive` | `R_TRIG` | `` |  |
| `s_bErrorReceive` | `BOOL` | `` |  |
| `s_nErrorIdSend` | `UDINT` | `` |  |
| `s_tonDisconnected` | `TON` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_Receive` | `` |
| `_m_Send` | `` |
| `m_AcknowledgeNewDataInBuffer` | `` |
| `m_Main` | `` |
| `m_Send` | `` |
| `m_SendAcknowledgeReceived` | `` |
| `m_SendReset` | `` |
