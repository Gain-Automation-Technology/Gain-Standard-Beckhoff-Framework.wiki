[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Logging/_DUTs/ITF_FB_LoggerToRemote.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/POUs/5_Auxiliary/Logging/_DUTs/ITF_FB_LoggerToRemote.TcIO)


# ITF_FB_LoggerToRemote (ITF)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_FB_LoggerToRemote {
        <<interface>>
        +p_nId : UDINT
        +p_nIdReaded : UDINT
        +p_stLogData : ST_FB_LoggerToRemote
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_FB_LoggerToRemote:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_nId` | `UDINT` | Data readed by remote response |
| `p_nIdReaded` | `UDINT` | Data readed by remote response |
| `p_stLogData` | [ST_FB_LoggerToRemote](ST_FB_LoggerToRemote-%28DUT%29-GSBF_Common) | Data that can be readed by remote |
