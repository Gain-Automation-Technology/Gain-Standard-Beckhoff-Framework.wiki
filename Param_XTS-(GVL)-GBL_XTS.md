
<div style="margin-bottom: 12px;">
	<a href="GBL_XTS-library" style="text-decoration:none;">⬅️ Back to GBL_XTS Library</a>
</div>

[Home](Home) · [GVLs](GVLs) · [GBL_XTS](GBL_XTS-library)

Source: [GBL_XTS/PARAMs/Param_XTS.TcGVL](https://github.com/Gain-Automation-Technology/GBL_XTS/blob/main/GBL_XTS/PARAMs/Param_XTS.TcGVL)

# Param_XTS (GVL)

## Parameter Structure

```mermaid
classDiagram
    class Param_XTS {
        &amp;lt;&amp;lt;GVL Parameters&amp;gt;&amp;gt;
        INT s_nMaxNrOfStations = 100
        INT s_nMaxNrOfMovers = 25
    }

    %% Styling
    classDef paramClass fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    class Param_XTS paramClass
```

## Variables


| Name | Type | Init | Description | Used By |
| ---- | ---- | ---- | ----------- | ------- |
| `s_nMaxNrOfStations` |`INT`| `100` |  |FB_XTS_Manager|
| `s_nMaxNrOfMovers` |`INT`| `25` |  |FB_XTS_Manager, FB_XTS_Station_Base|

