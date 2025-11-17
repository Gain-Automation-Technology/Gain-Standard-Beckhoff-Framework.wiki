
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/TcpIp/TcpIpResponder/F_sParseBuffer.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/TcpIp/TcpIpResponder/F_sParseBuffer.TcPOU)

# F_sParseBuffer (FUNCTION)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [InOuts](#inouts)- [Locals](#locals)
## Class Diagram

```mermaid
classDiagram
    class F_sParseBuffer {
        +i_sStartCharacters : STRING
        +i_sStopCharacters : STRING
        +i_sSeparationCharacters : STRING
        +i_bEnableCheckMessageLength : BOOL
        +i_bEnableLogging : BOOL
        +i_itfResponder : ITF_TcpIp_Responder
        +iq_sBuffer : STRING(255)
        +iq_asMessageSegments : ARRAY[1..GVL_TcpIpResponder.c_nMaxMessageSeqments] OF STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)
    }
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| iq_asMessageSegments | InOut | ARRAY[1..GVL_TcpIpResponder.c_nMaxMessageSeqments] OF STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize) | F_sParseBuffer |  |
| iq_sBuffer | InOut | STRING(255) | F_sParseBuffer |  |
| i_bEnableCheckMessageLength | Input | BOOL | F_sParseBuffer | Enable checking the length of the message with the value found in the first segment of the message. If message length is incorrect, the message will be ignored. |
| i_bEnableLogging | Input | BOOL | F_sParseBuffer | Write some debug information to output window |
| [i_itfResponder](ITF_TcpIp_Responder-%28ITF%29-GSBF_Common) | Input | ITF_TcpIp_Responder | F_sParseBuffer | An interface variable is always a reference, therefore the prefix 'iq_' is correct. |
| i_sSeparationCharacters | Input | STRING | F_sParseBuffer |  |
| i_sStartCharacters | Input | STRING | F_sParseBuffer |  |
| i_sStopCharacters | Input | STRING | F_sParseBuffer |  |


## Inputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_sStartCharacters` | `STRING` |  |
| `i_sStopCharacters` | `STRING` |  |
| `i_sSeparationCharacters` | `STRING` |  |
| `i_bEnableCheckMessageLength` | `BOOL` | Enable checking the length of the message with the value found in the first segment of the message. If message length is incorrect, the message will be ignored. |
| `i_bEnableLogging` | `BOOL` | Write some debug information to output window |
| `i_itfResponder` | [ITF_TcpIp_Responder](ITF_TcpIp_Responder-%28ITF%29-GSBF_Common) | An interface variable is always a reference, therefore the prefix 'iq_' is correct. |


## InOuts

| Name | Type | Description |
| ---- | ---- | ----------- |
| `iq_sBuffer` | `STRING(255)` |  |
| `iq_asMessageSegments` | `ARRAY[1..GVL_TcpIpResponder.c_nMaxMessageSeqments] OF STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)` |  |

## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `t_nStartCharPos` | `INT` |  |
| `t_nStopCharPos` | `INT` |  |
| `t_sMessage` | `STRING(255)` |  |
| `t_sBufferStart` | `STRING(255)` |  |



