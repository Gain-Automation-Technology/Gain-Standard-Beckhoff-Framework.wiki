
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_TcpIp_UsageExample (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/TcpIp/FB_TcpIp_UsageExample.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/TcpIp/FB_TcpIp_UsageExample.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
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

