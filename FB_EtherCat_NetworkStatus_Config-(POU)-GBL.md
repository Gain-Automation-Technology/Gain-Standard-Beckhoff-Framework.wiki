

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# FB_EtherCat_NetworkStatus_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Ethercat/EtherCat_NetworkStatus/DUTs/FB_EtherCat_NetworkStatus_Config.TcPOU](GBL/POUs/5_Auxiliary/Ethercat/EtherCat_NetworkStatus/DUTs/FB_EtherCat_NetworkStatus_Config.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)

## Class Diagram

```mermaid
classDiagram
    class FB_EtherCat_NetworkStatus_Config {
        +p_aitfCfgAlmECatSlaveDiag
        +p_itfCfgAlmECatMaster
    }

    class ITF_EtherCat_NetworkStatus_Config {
        <<interface>>
    }

    FB_EtherCat_NetworkStatus_Config ..|> ITF_EtherCat_NetworkStatus_Config : implements
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_EtherCat_NetworkStatus_Config | p_aitfCfgAlmECatSlaveDiag | Property |  |
| FB_EtherCat_NetworkStatus_Config | p_itfCfgAlmECatMaster | Property |  |

## Relationships

### Inheritance/Extension






