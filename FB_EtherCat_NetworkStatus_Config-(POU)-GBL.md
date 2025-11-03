
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Ethercat/EtherCat_NetworkStatus/DUTs/FB_EtherCat_NetworkStatus_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Ethercat/EtherCat_NetworkStatus/DUTs/FB_EtherCat_NetworkStatus_Config.TcPOU)

# FB_EtherCat_NetworkStatus_Config (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)

## Class Diagram

```mermaid
classDiagram
    class FB_EtherCat_NetworkStatus_Config {
        +p_aitfCfgAlmECatSlaveDiag
        +p_itfCfgAlmECatMaster
        +s_aitfCfgAlmECatSlaveDiag : ARRAY[0..3] OF ITF_AlarmHandler_Config
        +s_itfCfgAlmECatMaster : ITF_AlarmHandler_Config
    }

    class ITF_EtherCat_NetworkStatus_Config {
        <<interface>>
    }

    FB_EtherCat_NetworkStatus_Config ..|> ITF_EtherCat_NetworkStatus_Config : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| [p_aitfCfgAlmECatSlaveDiag](ITF_AlarmHandler_Config-%28ITF%29-GBL) | Property | ARRAY[0..3] OF ITF_AlarmHandler_Config | FB_EtherCat_NetworkStatus_Config |  |
| [p_itfCfgAlmECatMaster](ITF_AlarmHandler_Config-%28ITF%29-GBL) | Property | ITF_AlarmHandler_Config | FB_EtherCat_NetworkStatus_Config |  |

## Relationships

### Inheritance/Extension






