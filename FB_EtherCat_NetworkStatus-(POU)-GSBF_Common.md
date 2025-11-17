
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Ethercat/EtherCat_NetworkStatus/FB_EtherCat_NetworkStatus.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Ethercat/EtherCat_NetworkStatus/FB_EtherCat_NetworkStatus.TcPOU)

# FB_EtherCat_NetworkStatus (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)- [Locals](#locals)- [Methods](#methods)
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
| [p_itfConfig](ITF_EtherCat_NetworkStatus_Config-%28ITF%29-GSBF_Common) | Property | ITF_EtherCat_NetworkStatus_Config | FB_EtherCat_NetworkStatus | Gets the interface to the configuration |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GSBF_Common)
## Inputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_bReqEnable` | `BOOL` | Enable modules and alarms |
| `i_bSimulateEcatMasterState_Ok` | `BOOL` |  |
| `i_itfAlarmCollector` | `ITF_AlarmCollector_Connector` |  |

## Outputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `q_bStaNetworkOk` | `BOOL` | Network is Ok |


## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_bSimulateEcatMasterState` | `BOOL` | Simulate ethercat master state, set state ok |
| `s_bNetworkOk` | `BOOL` |  |
| `s_tonNetWorkOk` | `TON` |  |
| `s_bEnableEcatMasterDiag` | `ARRAY[1..Param_Machine.c_nNrOfEthercatMasters] OF BOOL` |  |
| `s_fbEcatMasterDiag` | [ARRAY[1..Param_Machine.c_nNrOfEthercatMasters] OF FB_EtherCat_Master](FB_EtherCat_Master-%28POU%29-GSBF_Common) |  |
| `s_fbConfig` | [FB_EtherCat_NetworkStatus_Config](FB_EtherCat_NetworkStatus_Config-%28POU%29-GSBF_Common) | Config |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_itfConfig` | `ITF_EtherCat_NetworkStatus_Config` | FB_EtherCat_NetworkStatus | Gets the interface to the configuration |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods

<details>
<summary><strong>m_Main</strong></summary>

Main method implementation
</details>
