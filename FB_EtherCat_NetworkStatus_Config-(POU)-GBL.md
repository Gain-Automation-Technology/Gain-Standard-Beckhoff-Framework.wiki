# FB_EtherCat_NetworkStatus_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Ethercat/EtherCat_NetworkStatus/DUTs/FB_EtherCat_NetworkStatus_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Ethercat/EtherCat_NetworkStatus/DUTs/FB_EtherCat_NetworkStatus_Config.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Properties](#properties)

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

## Relationships

### Inheritance/Extension

- Extends: —

### Interfaces/Implements

- Implements: `ITF_EtherCat_NetworkStatus_Config`

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_aitfCfgAlmECatSlaveDiag` |`ARRAY[0..3] OF ITF_AlarmHandler_Config`| `` |  |
| `s_itfCfgAlmECatMaster` |`ITF_AlarmHandler_Config`| `` |  |


## Properties

<details>
<summary><strong>p_aitfCfgAlmECatSlaveDiag</strong></summary>

```st
PROPERTY p_aitfCfgAlmECatSlaveDiag : ARRAY[0..3] OF ITF_AlarmHandler_Config
```

</details>

<details>
<summary><strong>p_itfCfgAlmECatMaster</strong></summary>

```st
PROPERTY p_itfCfgAlmECatMaster : ITF_AlarmHandler_Config
```

</details>

