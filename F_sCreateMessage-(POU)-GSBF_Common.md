
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/TcpIp/TcpIpResponder/F_sCreateMessage.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/TcpIp/TcpIpResponder/F_sCreateMessage.TcPOU)

# F_sCreateMessage (FUNCTION)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [InOuts](#inouts)- [Locals](#locals)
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


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| iq_asMessageSegments | InOut | ARRAY[1..GVL_TcpIpResponder.c_nMaxMessageSeqments-2] OF STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize) | F_sCreateMessage |  |
| i_sMessageType | Input | STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize) | F_sCreateMessage |  |
| i_sSeparationCharacters | Input | STRING | F_sCreateMessage |  |
| i_sStartCharacters | Input | STRING | F_sCreateMessage |  |
| i_sStopCharacters | Input | STRING | F_sCreateMessage |  |


## Inputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_sMessageType` | `STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)` |  |
| `i_sStartCharacters` | `STRING` |  |
| `i_sStopCharacters` | `STRING` |  |
| `i_sSeparationCharacters` | `STRING` |  |


## InOuts

| Name | Type | Description |
| ---- | ---- | ----------- |
| `iq_asMessageSegments` | `ARRAY[1..GVL_TcpIpResponder.c_nMaxMessageSeqments-2] OF STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)` |  |

## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `t_nIndex` | `USINT` |  |
| `t_nMessageLength` | `INT` |  |



