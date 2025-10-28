

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# FB_TcpIp_UsageExample (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/TcpIp/FB_TcpIp_UsageExample.TcPOU](GBL/POUs/5_Auxiliary/TcpIp/FB_TcpIp_UsageExample.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Methods](#methods)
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


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_TcpIp_UsageExample | m_TcpIp_Responder | Method | Method for processing a message of type AC1, reconstruct the message and writes it a local variable of the responding function block. Method returns TRUE when method is called and FALSE when the message type is not &#39;AC1&#39;. |
| FB_Base | m_Main | Method | Main method of the FB |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)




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
<details>
<summary><strong>m_Main <em>(inherited from FB_Base)</em></strong></summary>

Main method of the FB
</details>
