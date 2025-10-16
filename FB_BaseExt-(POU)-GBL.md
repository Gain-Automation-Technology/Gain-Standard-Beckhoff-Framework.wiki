
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_BaseExt (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Base/FB_BaseExt.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Base/FB_BaseExt.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class FB_BaseExt {
        +m_AddHmi(): BOOL
    }

    class FB_Base {
    }

    FB_BaseExt --|> FB_Base : extends

    class ITF_Base {
        <<interface>>
    }

    FB_BaseExt ..|> ITF_Base : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_Base`


## Methods

<details>
<summary><strong>_m_CheckInitialization</strong></summary>

Check initialization

</details>

<details>
<summary><strong>_m_InitInterfaces</strong> → BOOL;</summary>

Module initialization, set config interface.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfConfig` | `ITF_BaseExt_Config` | INPUT |  |
| `i_itfStatistics` | `ITF_BaseExt_Statistics` | INPUT |  |

#### Returns
**BOOL;**

</details>

