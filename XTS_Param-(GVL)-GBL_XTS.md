[Home](Home) · [GVLs](GVLs) · [GBL_XTS](GBL_XTS-library)

Source: [GBL_XTS/GVLs/XTS_Param.TcGVL](https://github.com/Gain-Automation-Technology/GBL_XTS/blob/main/GBL_XTS/GVLs/XTS_Param.TcGVL)

# XTS_Param (GVL)

## Parameter Structure

```mermaid
classDiagram
    class XTS_Param {
        &amp;lt;&amp;lt;GVL Parameters&amp;gt;&amp;gt;
        INT s_nMaxNrOfStations = 100
        INT s_nMaxNrOfMovers = 25
    }

    %% Styling
    classDef paramClass fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    class XTS_Param paramClass
```

## Variables

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_nMaxNrOfStations` |`INT`| `100` |  |
| `s_nMaxNrOfMovers` |`INT`| `25` |  |

