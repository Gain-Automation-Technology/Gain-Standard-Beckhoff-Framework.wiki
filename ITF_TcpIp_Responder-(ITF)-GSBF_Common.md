
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_TcpIp_Responder (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/TcpIp/TcpIpResponder/ITF_TcpIp_Responder.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/TcpIp/TcpIpResponder/ITF_TcpIp_Responder.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class ITF_TcpIp_Responder {
        <<interface>>
        +m_TcpIp_Responder() BOOL
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_TcpIp_Responder:::interfaceClass
```

## Methods

<details>
<summary><strong>m_TcpIp_Responder</strong> → BOOL</summary>

Method for processing a message of type AC1, reconstruct the message and writes it a local variable of the responding function block

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bEnableLogging` | `BOOL` | INPUT | Write some debug information to output window |
| `iq_asMessageSegments` | `ARRAY[1..GVL_TcpIpResponder.c_nMaxMessageSeqments] OF STRING(GVL_TcpIpResponder.c_nMaxMessageSegmentSize)` | INOUT | Iq as message segments |

#### Returns
**BOOL**
</details>

