
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/TcpIp/TcpIpResponder/F_sParseBuffer.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/TcpIp/TcpIpResponder/F_sParseBuffer.TcPOU)


# F_sParseBuffer (FUNCTION)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [InOuts](#inouts)

Function to parse the buffer, returns BOOL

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

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_sStartCharacters` | `STRING` |  | Start characters |
| `i_sStopCharacters` | `STRING` |  | Stop characters |
| `i_sSeparationCharacters` | `STRING` |  | Separation characters |
| `i_bEnableCheckMessageLength` | `BOOL` |  | Enable checking the length of the message with the value found in the first segment of the message. If message length is incorrect, the message will be ignored. |
| `i_bEnableLogging` | `BOOL` |  | Write some debug information to output window |
| `i_itfResponder` | `ITF_TcpIp_Responder` |  | An interface variable is always a reference, therefore the prefix 'iq_' is correct. |








## InOuts
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `iq_sBuffer` | `STRING(255)` |  | Iq s buffer |
| `iq_asMessageSegments` | `ARRAY[1..GVL_TcpIpResponder.c_nMaxMessageSeqments] OF STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)` |  | Iq as message segments |




