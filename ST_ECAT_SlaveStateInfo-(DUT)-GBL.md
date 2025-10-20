
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Ethercat/EtherCat_Diagnostics/DUTs/ST_ECAT_SlaveStateInfo.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Ethercat/EtherCat_Diagnostics/DUTs/ST_ECAT_SlaveStateInfo.TcDUT)

# ST_ECAT_SlaveStateInfo (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_ECAT_SlaveStateInfo {
        DINT nIndex
        STRING sName
        STRING sType
        STRING StateAsString
        UINT nECAddr
        BOOL bDiagData
        ST_EcCrcErrorEx stPortCRCErrors
        UDINT nSumCRCErrors
        ST_ECAT_SlaveState stState
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_ECAT_SlaveStateInfo structClass
```

## Members

| Name | Type | Init |
| ---- | ---- | ---- |
| `nIndex` |`DINT`| `` |
| `sName` |`STRING`| `` |
| `sType` |`STRING`| `` |
| `nECAddr` |`UINT`| `` |
| `bDiagData` |`BOOL`| `` |
| `stPortCRCErrors` |`ST_EcCrcErrorEx`| `` |
| `nSumCRCErrors` |`UDINT`| `` |
| `stState` |[ST_ECAT_SlaveState](ST_ECAT_SlaveState-%28DUT%29-GBL)| `` |
| `StateAsString` |`STRING`| `` |

