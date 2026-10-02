[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/TcpIp/TcpIpResponder/GVL_TcpIpResponder.TcGVL](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/POUs/5_Auxiliary/TcpIp/TcpIpResponder/GVL_TcpIpResponder.TcGVL)


# GVL_TcpIpResponder (GVL)

## Class Diagram

```mermaid
classDiagram
    class GVL_TcpIpResponder {
        <<GVL Parameters>>
        USINT c_nMaxMessageSeqments = 15
        USINT c_nMaxMessageSegmentSize = 25
    }

    %% Styling
    classDef paramClass fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    class GVL_TcpIpResponder:::paramClass
```

## Variables

| Name | Type | Init | Description | Used By |
| ---- | ---- | ---- | ----------- | ------- |
| `c_nMaxMessageSeqments` |`USINT`| `15` |  |-|
| `c_nMaxMessageSegmentSize` |`USINT`| `25` |  |-|

