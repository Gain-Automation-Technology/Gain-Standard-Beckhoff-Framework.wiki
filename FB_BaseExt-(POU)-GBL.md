# FB_BaseExt (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Base/FB_BaseExt.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Base/FB_BaseExt.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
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

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bInitInterfacesDone` |`BOOL`| `FALSE` |  |
| `s_itfStatistics_fbBase` |`ITF_BaseExt_Statistics`| `` | Statistics |
| `s_fbStatistics_fbBase` |`FB_BaseExt_Statistics`| `` |  |
| `s_itfConfig_fbBase` |`ITF_BaseExt_Config`| `` | Config |
| `s_fbConfig_fbBase` |`FB_BaseExt_Config`| `` |  |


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

