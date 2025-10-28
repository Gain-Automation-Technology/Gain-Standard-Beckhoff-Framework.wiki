

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# F_sParseBuffer (FUNCTION)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/TcpIp/TcpIpResponder/F_sParseBuffer.TcPOU](GBL/POUs/5_Auxiliary/TcpIp/TcpIpResponder/F_sParseBuffer.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [InOuts](#inouts)
## Class Diagram

```mermaid
classDiagram
    class F_sParseBuffer {
        +i_sStartCharacters : STRING
        +i_sStopCharacters : STRING
        +i_sSeperationCharacters : STRING
        +i_bEnableCheckMessageLength : BOOL
        +i_bEnableLogging : BOOL
        +i_itfResponder : ITF_TcpIp_Responder
        +iq_sBuffer : STRING(255)
        +iq_asMessageSegments : ARRAY[1..GVL_TcpIpResponder.c_nMaxMessageSeqments] OF STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)
    }
```




## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_sStartCharacters` | `STRING` | `` |  |
| `i_sStopCharacters` | `STRING` | `` |  |
| `i_sSeperationCharacters` | `STRING` | `` |  |
| `i_bEnableCheckMessageLength` | `BOOL` | `FALSE` | Enable checking the length of the message with the value found in the first segment of the message. If message length is incorrect, the message will be ignored. |
| `i_bEnableLogging` | `BOOL` | `FALSE` | Write some debug information to output window |
| `i_itfResponder` | `ITF_TcpIp_Responder` | `` | An interface variable is always a reference, therefore the prefix &#39;iq_&#39; is correct. |


## InOuts

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `iq_sBuffer` | `STRING(255)` | `` |  |
| `iq_asMessageSegments` | `ARRAY[1..GVL_TcpIpResponder.c_nMaxMessageSeqments] OF STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)` | `` |  |


