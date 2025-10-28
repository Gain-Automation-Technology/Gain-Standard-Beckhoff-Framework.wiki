

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# F_sCreateMessage (FUNCTION)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/TcpIp/TcpIpResponder/F_sCreateMessage.TcPOU](GBL/POUs/5_Auxiliary/TcpIp/TcpIpResponder/F_sCreateMessage.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [InOuts](#inouts)
## Class Diagram

```mermaid
classDiagram
    class F_sCreateMessage {
        +i_sMessageType : STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)
        +i_sStartCharacters : STRING
        +i_sStopCharacters : STRING
        +i_sSeperationCharacters : STRING
        +iq_asMessageSegments : ARRAY[1..GVL_TcpIpResponder.c_nMaxMessageSeqments-2] OF STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)
    }
```




## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_sMessageType` | `STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)` | `` |  |
| `i_sStartCharacters` | `STRING` | `` |  |
| `i_sStopCharacters` | `STRING` | `` |  |
| `i_sSeperationCharacters` | `STRING` | `` |  |


## InOuts

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `iq_asMessageSegments` | `ARRAY[1..GVL_TcpIpResponder.c_nMaxMessageSeqments-2] OF STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)` | `` |  |


