
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/TcpIp/FB_TcpIp_UsageExample.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/TcpIp/FB_TcpIp_UsageExample.TcPOU)


# FB_TcpIp_UsageExample (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [InOuts](#inouts)
- [Properties](#properties)
- [Methods](#methods)

This FunctionBlock is used as an usage example for the FunctionBlock FB_TcpIp.
In this example an connection with a remote server is made and data can be received and/or sent.

## Class Diagram
```mermaid
classDiagram
    class FB_TcpIp_UsageExample {
        +m_TcpIp_Responder()
        +m_Main() : FB_Base
        +p_sInstancePath : FB_Base
    }

    class FB_Base {
    }

    FB_TcpIp_UsageExample --|> FB_Base : extends

    class ITF_TcpIp_Responder {
        <<interface>>
    }

    FB_TcpIp_UsageExample ..|> ITF_TcpIp_Responder : implements
```









## InOuts
| Method | Name | Type | Description |
| ------ | ---- | ---- | ----------- |
| `m_TcpIp_Responder` | `iq_asMessageSegments` | `ARRAY [1..GVL_TcpIpResponder.c_nMaxMessageSeqments] OF STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)` |  |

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
