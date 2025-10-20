
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# F_sCreateMessage (FUNCTION)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/TcpIp/TcpIpResponder/F_sCreateMessage.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/TcpIp/TcpIpResponder/F_sCreateMessage.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)
- [InOuts](#inouts)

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
| `i_sMessageType` |`STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)`| `` |  |
| `i_sStartCharacters` |`STRING`| `` |  |
| `i_sStopCharacters` |`STRING`| `` |  |
| `i_sSeperationCharacters` |`STRING`| `` |  |

## InOuts

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `iq_asMessageSegments` |`ARRAY[1..GVL_TcpIpResponder.c_nMaxMessageSeqments-2] OF STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)`| `` |  |


