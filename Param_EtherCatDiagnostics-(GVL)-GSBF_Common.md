
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [GVLs](GVLs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/PARAMs/Param_EtherCatDiagnostics.TcGVL](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/PARAMs/Param_EtherCatDiagnostics.TcGVL)

# Param_EtherCatDiagnostics (GVL)

## Class Diagram

```mermaid
classDiagram
    class Param_EtherCatDiagnostics {
        <<GVL Parameters>>
        UINT c_nMaxNumberOfEtherCatMasters = 10
        UINT c_nMaxNumberOfEtherCatSlaves = 100
    }

    %% Styling
    classDef paramClass fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    class Param_EtherCatDiagnostics:::paramClass
```

## Variables


| Name | Type | Init | Description | Used By |
| ---- | ---- | ---- | ----------- | ------- |
| `c_nMaxNumberOfEtherCatMasters` |`UINT`| `10` | Maximum number of etherCAT masters in hardware configuration |FB_EtherCatMasterDiag, FB_EthercatDiagnostics|
| `c_nMaxNumberOfEtherCatSlaves` |`UINT`| `100` | Maximum number of slaves for each EtherCat master |FB_EtherCatMasterDiag, ST_EtherCATMasterInfo|

