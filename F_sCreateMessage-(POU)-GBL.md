# F_sCreateMessage (FUNCTION)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/TcpIp/TcpIpResponder/F_sCreateMessage.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/TcpIp/TcpIpResponder/F_sCreateMessage.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [InOuts](#inouts)
- [Locals](#locals)

## Class Diagram

```mermaid
classDiagram
    class F_sCreateMessage {
        +i_sMessageType: STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)
        +i_sStartCharacters: STRING
        +i_sStopCharacters: STRING
        +i_sSeperationCharacters: STRING
        -t_nIndex: USINT
        -t_nMessageLength: INT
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

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `t_nIndex` |`USINT`| `` |  |
| `t_nMessageLength` |`INT`| `` |  |


