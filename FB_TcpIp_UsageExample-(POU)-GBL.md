# FB_TcpIp_UsageExample (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/TcpIp/FB_TcpIp_UsageExample.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/TcpIp/FB_TcpIp_UsageExample.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class FB_TcpIp_UsageExample {
        -c_sStartCharacters: STRING
        -c_sStopCharacters: STRING
        -c_sSeperationCharacters: STRING
        +m_TcpIp_Responder()
        +m_AddHmi(): BOOL
    }

    class FB_Base {
    }

    FB_TcpIp_UsageExample --|> FB_Base : extends

    class ITF_TcpIp_Responder {
        <<interface>>
    }

    FB_TcpIp_UsageExample ..|> ITF_TcpIp_Responder : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_TcpIp_Responder`

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `c_sStartCharacters` |`STRING`| `&#39;&amp;&#39;` |  |
| `c_sStopCharacters` |`STRING`| `&#39;*&#39;` |  |
| `c_sSeperationCharacters` |`STRING`| `&#39;` |  |
| `s_fbTcpIp` |`FB_TcpIp`| `` | TcpIp |
| `s_sBuffer` |`STRING(255)`| `` | Required memory for storing message info |
| `s_asReceivedMessageSegments` |`ARRAY[1..GVL_TcpIpResponder.c_nMaxMessageSeqments] OF STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)`| `` |  |
| `s_asToSendMessageSegments` |`ARRAY[1..GVL_TcpIpResponder.c_nMaxMessageSeqments-2] OF STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)`| `` |  |
| `s_bReqTcpIpEnable` |`BOOL`| `` | Control bits |
| `s_bReqSend` |`BOOL`| `` |  |
| `s_bRequireSendAck` |`BOOL`| `` |  |
| `s_bReqQuerySendAck` |`BOOL`| `` |  |
| `s_bReqSendReset` |`BOOL`| `` |  |
| `s_sReceivedMessage` |`STRING(255)`| `` | For testing and demonstration |
| `s_sMessageToSend` |`STRING(255)`| `` |  |


## Methods

<details>
<summary><strong>m_TcpIp_Responder</strong></summary>

Method for processing a message of type AC1, reconstruct the message and writes it a local variable of the responding function block.
Method returns TRUE when method is called and FALSE when the message type is not &#39;AC1&#39;.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `iq_asMessageSegments` | `ARRAY [1..GVL_TcpIpResponder.c_nMaxMessageSeqments] OF STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)` | INOUT |  |

</details>

