
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/TcpIp/FB_TcpIp_UsageExample.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/TcpIp/FB_TcpIp_UsageExample.TcPOU)

# FB_TcpIp_UsageExample (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Locals](#locals)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_TcpIp_UsageExample {
        +m_TcpIp_Responder()
        +m_Main() : FB_Base
        +p_sInstancePath : FB_Base
        +s_fbTcpIp : FB_TcpIp
        +s_sBuffer : STRING(255)
        +s_asReceivedMessageSegments : ARRAY[1..GVL_TcpIpResponder.c_nMaxMessageSeqments] OF STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)
        +s_asToSendMessageSegments : ARRAY[1..GVL_TcpIpResponder.c_nMaxMessageSeqments-2] OF STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)
        +s_bReqTcpIpEnable : BOOL
        +s_bReqSend : BOOL
        +s_bRequireSendAck : BOOL
        +s_bReqQuerySendAck : BOOL
        +s_bReqSendReset : BOOL
        +s_sReceivedMessage : STRING(255)
        +s_sMessageToSend : STRING(255)
    }

    class FB_Base {
    }

    FB_TcpIp_UsageExample --|> FB_Base : extends

    class ITF_TcpIp_Responder {
        <<interface>>
    }

    FB_TcpIp_UsageExample ..|> ITF_TcpIp_Responder : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_Main | Method |  | [FB_Base](FB_Base-%28POU%29-GSBF_Common) | Main method of the FB |
| m_TcpIp_Responder | Method |  | FB_TcpIp_UsageExample | Method for processing a message of type AC1, reconstruct the message and writes it a local variable of the responding function block. Method returns TRUE when method is called and FALSE when the message type is not 'AC1'. |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GSBF_Common)



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `c_sStartCharacters` | `STRING` |  |
| `c_sStopCharacters` | `STRING` |  |
| `c_sSeparationCharacters` | `STRING` |  |
| `s_fbTcpIp` | [FB_TcpIp](FB_TcpIp-%28POU%29-GSBF_Common) | TcpIp |
| `s_sBuffer` | `STRING(255)` | Required memory for storing message info |
| `s_asReceivedMessageSegments` | `ARRAY[1..GVL_TcpIpResponder.c_nMaxMessageSeqments] OF STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)` |  |
| `s_asToSendMessageSegments` | `ARRAY[1..GVL_TcpIpResponder.c_nMaxMessageSeqments-2] OF STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)` |  |
| `s_bReqTcpIpEnable` | `BOOL` | Control bits |
| `s_bReqSend` | `BOOL` |  |
| `s_bRequireSendAck` | `BOOL` |  |
| `s_bReqQuerySendAck` | `BOOL` |  |
| `s_bReqSendReset` | `BOOL` |  |
| `s_sReceivedMessage` | `STRING(255)` | For testing and demonstration |
| `s_sMessageToSend` | `STRING(255)` |  |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods

<details>
<summary><strong>m_TcpIp_Responder</strong></summary>

Method for processing a message of type AC1, reconstruct the message and writes it a local variable of the responding function block.
Method returns TRUE when method is called and FALSE when the message type is not 'AC1'.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `iq_asMessageSegments` | `ARRAY [1..GVL_TcpIpResponder.c_nMaxMessageSeqments] OF STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)` | INOUT |  |
</details>
<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
