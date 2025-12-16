
<div style="margin-bottom: 12px;">
	<a href="GSBF_HMI-library" style="text-decoration:none;">⬅️ Back to GSBF_HMI Library</a>
</div>

[Home](Home) · [GVLs](GVLs) · [GSBF_HMI](GSBF_HMI-library)

Source: [GSBF_HMI/PARAMs/Param_GSBF_AlarmHmi.TcGVL](https://github.com/Gain-Automation-Technology/GSBF_HMI/blob/main/GSBF_HMI/PARAMs/Param_GSBF_AlarmHmi.TcGVL)

# Param_GBL_AlarmHmi (GVL)

## 🏗️ Parameter Structure

```mermaid
classDiagram
    class Param_GBL_AlarmHmi {
        <<GVL Parameters>>
        INT c_nMaxMsgWords = 100
        INT c_nMaxMsgBits = 15
        INT c_nMaxMsgInList = 100
    }

    %% Styling
    classDef paramClass fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    class Param_GBL_AlarmHmi:::paramClass
```

## 🌐 Variables


| Name | Type | Init | Description | Used By |
| ---- | ---- | ---- | ----------- | ------- |
| `c_nMaxMsgWords` |`INT`| `100` | Messages array dimentions |-|
| `c_nMaxMsgBits` |`INT`| `15` |  |-|
| `c_nMaxMsgInList` |`INT`| `100` |  |-|

