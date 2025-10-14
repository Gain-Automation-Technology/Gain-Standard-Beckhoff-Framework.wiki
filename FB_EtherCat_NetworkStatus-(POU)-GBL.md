# FB_EtherCat_NetworkStatus (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Ethercat/EtherCat_NetworkStatus/FB_EtherCat_NetworkStatus.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Ethercat/EtherCat_NetworkStatus/FB_EtherCat_NetworkStatus.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Locals](#locals)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class FB_EtherCat_NetworkStatus {
        +i_bReqEnable: BOOL
        +i_bSimulateEcatMasterState_Ok: BOOL
        +i_stConfig: ST_ECAT_NetworkStatus_Config
        +i_itfAlarmCollector: ITF_AlarmCollector_Connector
        +q_bStaNetworkOk: BOOL
        +m_Main()
        +m_AddHmi(): BOOL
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


## Related Components

This POU uses the following components:- `ITF_AlarmCollector_Connector`- `ST_ECAT_NetworkStatus_Config`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqEnable` |`BOOL`| `` | Enable modules and alarms |
| `i_bSimulateEcatMasterState_Ok` |`BOOL`| `` |  |
| `i_stConfig` |[ST_ECAT_NetworkStatus_Config](ST_ECAT_NetworkStatus_Config-%28DUT%29-GBL)| `` |  |
| `i_itfAlarmCollector` |`ITF_AlarmCollector_Connector`| `` |  |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaNetworkOk` |`BOOL`| `` | Network is Ok |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bSimulateEcatMasterState` |`BOOL`| `` | Simulate ethercat master state, set state ok |
| `s_bNetworkOk` |`BOOL`| `` |  |
| `s_tonNetWorkOk` |`TON`| `` |  |
| `s_bEnableEcatMasterDiag` |`ARRAY[1..Param_Machine.c_nNrOfEthercatMasters] OF BOOL`| `` |  |
| `s_fbEcatMasterDiag` |`ARRAY[1..Param_Machine.c_nNrOfEthercatMasters] OF FB_EtherCat_Master`| `` |  |


## Methods

<details>
<summary><strong>m_Main</strong></summary>

Main method implementation

</details>

