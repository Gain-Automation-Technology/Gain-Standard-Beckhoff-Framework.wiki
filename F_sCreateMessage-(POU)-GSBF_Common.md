
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/TcpIp/TcpIpResponder/F_sCreateMessage.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/TcpIp/TcpIpResponder/F_sCreateMessage.TcPOU)


# F_sCreateMessage (FUNCTION)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [InOuts](#inouts)

Function to create message, returns string

## Class Diagram
```mermaid
classDiagram
    class F_sCreateMessage {
        +i_sMessageType : STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)
        +i_sStartCharacters : STRING
        +i_sStopCharacters : STRING
        +i_sSeparationCharacters : STRING
        +iq_asMessageSegments : ARRAY[1..GVL_TcpIpResponder.c_nMaxMessageSeqments-2] OF STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)
    }
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_sMessageType` | `STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)` |  | Message type |
| `i_sStartCharacters` | `STRING` |  | Start characters |
| `i_sStopCharacters` | `STRING` |  | Stop characters |
| `i_sSeparationCharacters` | `STRING` |  | Separation characters |








## InOuts
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `iq_asMessageSegments` | `ARRAY[1..GVL_TcpIpResponder.c_nMaxMessageSeqments-2] OF STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)` |  | Iq as message segments |




