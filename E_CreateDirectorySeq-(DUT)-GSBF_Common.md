[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/FileHandling/FB_CreateDirectory/DUTs/E_CreateDirectorySeq.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/POUs/5_Auxiliary/FileHandling/FB_CreateDirectory/DUTs/E_CreateDirectorySeq.TcDUT)


# E_CreateDirectorySeq (ENUM)


## Class Diagram

```mermaid
classDiagram
    class E_CreateDirectorySeq {
        <<enumeration>>
        Init = 0
        Start
        CreatePath
        CreatePathBusy
        Ready = 10000
        Error = 20000
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_CreateDirectorySeq:::enumClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `Init` |``| `0` | Reset sequence state |
| `Start` |``| `` | Start request received |
| `CreatePath` |``| `` | Trigger directory creation |
| `CreatePathBusy` |``| `` | Wait until create operation completes |
| `Ready` |``| `10000` | Sequence completed successfully |
| `Error` |``| `20000` | Sequence completed with error |

