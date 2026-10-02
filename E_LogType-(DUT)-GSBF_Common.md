[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Logging/_DUTs/E_LogType.TcTLEO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/POUs/5_Auxiliary/Logging/_DUTs/E_LogType.TcTLEO)


# E_LogType (ENUM)


## Class Diagram

```mermaid
classDiagram
    class E_LogType {
        <<enumeration>>
        File
        Database
        Output
        OutputAndFile
        OutputAndDatabase
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_LogType:::enumClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `File` |``| `` | Logging to file |
| `Database` |``| `` | Logging to data base |
| `Output` |``| `` | Logging to TwinCAT output windows |
| `OutputAndFile` |``| `` | Write to TwinCAT output window and to file |
| `OutputAndDatabase` |``| `` | Write to TwinCAT output window and to file |

