# F_sParseMessage (FUNCTION)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/TcpIp/TcpIpResponder/F_sParseMessage.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/TcpIp/TcpIpResponder/F_sParseMessage.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [InOuts](#inouts)
- [Locals](#locals)

## Class Diagram

```mermaid
classDiagram
    class F_sParseMessage {
        +i_sMessage: STRING(255)
        +i_sSeparationCharacters: STRING
        +i_bEnableCheckMessageLength: BOOL = FALSE
        +i_bEnableLogging: BOOL = FALSE
        +i_itfResponder: ITF_TcpIp_Responder
        -t_bMaxSegmentSizeExceeded: BOOL
        -t_sTooLargeMessageSegment: STRING(255)
        -t_nMessageLength: INT
    }
```


## 🔗 Related Components

This component uses the following components:

- `ITF_TcpIp_Responder`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_sMessage` |`STRING(255)`| `` |  |
| `i_sSeparationCharacters` |`STRING`| `` |  |
| `i_bEnableCheckMessageLength` |`BOOL`| `FALSE` | Enable checking the length of the message with the value found in the first segment of the message. If message length is incorrect, the message will be ignored. |
| `i_bEnableLogging` |`BOOL`| `FALSE` | Write some debug information to output window. |
| `i_itfResponder` |`ITF_TcpIp_Responder`| `` | An interface variable is always a reference, therefore the prefix &#39;iq_&#39; is correct. |

## InOuts

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `iq_asMessageSegments` |`ARRAY[1..GVL_TcpIpResponder.c_nMaxMessageSeqments] OF STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)`| `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `t_bMaxSegmentSizeExceeded` |`BOOL`| `` |  |
| `t_sTooLargeMessageSegment` |`STRING(255)`| `` |  |
| `t_nMessageLength` |`INT`| `` |  |
| `t_sUnparsedMessagePart` |`STRING(255)`| `` |  |
| `t_nSeparationCharPos` |`INT`| `` |  |
| `t_nIndex` |`USINT`| `` |  |


