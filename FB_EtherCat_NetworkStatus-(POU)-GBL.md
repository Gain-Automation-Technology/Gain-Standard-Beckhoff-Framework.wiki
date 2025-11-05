
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Ethercat/EtherCat_NetworkStatus/FB_EtherCat_NetworkStatus.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Ethercat/EtherCat_NetworkStatus/FB_EtherCat_NetworkStatus.TcPOU)

# FB_EtherCat_NetworkStatus (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_EtherCat_NetworkStatus {
        +m_Main()
        +p_itfConfig
        +p_sInstancePath : FB_Base
        +i_bReqEnable : BOOL
        +i_bSimulateEcatMasterState_Ok : BOOL
        +i_itfAlarmCollector : ITF_AlarmCollector_Connector
        +q_bStaNetworkOk : BOOL
        +s_bSimulateEcatMasterState : BOOL
        +s_bNetworkOk : BOOL
        +s_tonNetWorkOk : TON
        +s_bEnableEcatMasterDiag : ARRAY[1..Param_Machine.c_nNrOfEthercatMasters] OF BOOL
        +s_fbEcatMasterDiag : ARRAY[1..Param_Machine.c_nNrOfEthercatMasters] OF FB_EtherCat_Master
        +s_fbConfig : FB_EtherCat_NetworkStatus_Config
    }

    class FB_Base {
    }

    FB_EtherCat_NetworkStatus --|> FB_Base : extends
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| i_bReqEnable | Input | BOOL | FB_EtherCat_NetworkStatus | Enable modules and alarms |
| i_bSimulateEcatMasterState_Ok | Input | BOOL | FB_EtherCat_NetworkStatus |  |
| i_itfAlarmCollector | Input | ITF_AlarmCollector_Connector | FB_EtherCat_NetworkStatus |  |
| m_Main | Method |  | FB_EtherCat_NetworkStatus | Main method implementation |
| q_bStaNetworkOk | Output | BOOL | FB_EtherCat_NetworkStatus | Network is Ok |
| [p_itfConfig](ITF_EtherCat_NetworkStatus_Config-%28ITF%29-GBL) | Property | ITF_EtherCat_NetworkStatus_Config | FB_EtherCat_NetworkStatus | Gets the interface to the configuration |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GBL) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqEnable` | `BOOL` | `` | Enable modules and alarms |
| `i_bSimulateEcatMasterState_Ok` | `BOOL` | `` |  |
| `i_itfAlarmCollector` | `ITF_AlarmCollector_Connector` | `` |  |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaNetworkOk` | `BOOL` | `` | Network is Ok |



## Methods

<details>
<summary><strong>m_Main</strong></summary>

Main method implementation
</details>
