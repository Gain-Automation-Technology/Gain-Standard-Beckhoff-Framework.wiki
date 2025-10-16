
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_EtherCat_NetworkStatus (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Ethercat/EtherCat_NetworkStatus/FB_EtherCat_NetworkStatus.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Ethercat/EtherCat_NetworkStatus/FB_EtherCat_NetworkStatus.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_EtherCat_NetworkStatus {
        +i_bReqEnable: BOOL
        +i_bSimulateEcatMasterState_Ok: BOOL
        +i_itfAlarmCollector: ITF_AlarmCollector_Connector
        +q_bStaNetworkOk: BOOL
        +m_Main()
        +m_AddHmi(): BOOL
        +p_itfConfig
    }

    class FB_Base {
    }

    FB_EtherCat_NetworkStatus --|> FB_Base : extends
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: —


## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqEnable` |`BOOL`| `` | Enable modules and alarms |
| `i_bSimulateEcatMasterState_Ok` |`BOOL`| `` |  |
| `i_itfAlarmCollector` |`ITF_AlarmCollector_Connector`| `` |  |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaNetworkOk` |`BOOL`| `` | Network is Ok |


## Methods

<details>
<summary><strong>m_Main</strong></summary>

Main method implementation

</details>

## Properties

<details>
<summary><strong>p_itfConfig</strong></summary>

```st
PROPERTY p_itfConfig
```

</details>

