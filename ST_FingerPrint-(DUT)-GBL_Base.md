[Home](Home) · [Data Types](Data-Types) · [GBL_Base](GBL_Base-library)

Source: [GBL_Base/POUs/1_Management_Layer/LicenseManagement/DUTs/ST_FingerPrint.TcDUT](https://github.com/Gain-Automation-Technology/GBL_Base/blob/main/GBL_Base/POUs/1_Management_Layer/LicenseManagement/DUTs/ST_FingerPrint.TcDUT)

# ST_FingerPrint (UNKNOWN)

## Structure

```mermaid
classDiagram
    class ST_FingerPrint {
        STRING(36) sId
        TIME tmActionDelay
        E_LicenseNotValidAction eNotValidAction
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_FingerPrint structClass
```

## Members

| Name | Type | Init |
| ---- | ---- | ---- |
| `sId` |`STRING(36)`| `&#39;00000000-0000-0000-0000-000000000000&#39;` |
| `tmActionDelay` |`TIME`| `T#1D` |
| `eNotValidAction` |[E_LicenseNotValidAction](E_LicenseNotValidAction-%28DUT%29-GBL_Base)| `E_LicenseNotValidAction.Invalid` |

