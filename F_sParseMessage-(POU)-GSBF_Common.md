
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/TcpIp/TcpIpResponder/F_sParseMessage.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/TcpIp/TcpIpResponder/F_sParseMessage.TcPOU)

# F_sParseMessage (FUNCTION)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [InOuts](#inouts)- [Locals](#locals)
## Class Diagram

```mermaid
classDiagram
    class F_sParseMessage {
        +i_sMessage : STRING(255)
        +i_sSeparationCharacters : STRING
        +i_bEnableCheckMessageLength : BOOL
        +i_bEnableLogging : BOOL
        +i_itfResponder : ITF_TcpIp_Responder
        +iq_asMessageSegments : ARRAY[1..GVL_TcpIpResponder.c_nMaxMessageSeqments] OF STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)
    }
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| iq_asMessageSegments | InOut | ARRAY[1..GVL_TcpIpResponder.c_nMaxMessageSeqments] OF STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize) | F_sParseMessage |  |
| i_bEnableCheckMessageLength | Input | BOOL | F_sParseMessage | Enable checking the length of the message with the value found in the first segment of the message. If message length is incorrect, the message will be ignored. |
| i_bEnableLogging | Input | BOOL | F_sParseMessage | Write some debug information to output window. |
| [i_itfResponder](ITF_TcpIp_Responder-%28ITF%29-GSBF_Common) | Input | ITF_TcpIp_Responder | F_sParseMessage | An interface variable is always a reference, therefore the prefix 'iq_' is correct. |
| i_sMessage | Input | STRING(255) | F_sParseMessage |  |
| i_sSeparationCharacters | Input | STRING | F_sParseMessage |  |


## Inputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_sMessage` | `STRING(255)` |  |
| `i_sSeparationCharacters` | `STRING` |  |
| `i_bEnableCheckMessageLength` | `BOOL` | Enable checking the length of the message with the value found in the first segment of the message. If message length is incorrect, the message will be ignored. |
| `i_bEnableLogging` | `BOOL` | Write some debug information to output window. |
| `i_itfResponder` | [ITF_TcpIp_Responder](ITF_TcpIp_Responder-%28ITF%29-GSBF_Common) | An interface variable is always a reference, therefore the prefix 'iq_' is correct. |


## InOuts

| Name | Type | Description |
| ---- | ---- | ----------- |
| `iq_asMessageSegments` | `ARRAY[1..GVL_TcpIpResponder.c_nMaxMessageSeqments] OF STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)` |  |

## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `t_bMaxSegmentSizeExceeded` | `BOOL` |  |
| `t_sTooLargeMessageSegment` | `STRING(255)` |  |
| `t_nMessageLength` | `INT` |  |
| `t_sUnparsedMessagePart` | `STRING(255)` |  |
| `t_nSeparationCharPos` | `INT` |  |
| `t_nIndex` | `USINT` |  |



