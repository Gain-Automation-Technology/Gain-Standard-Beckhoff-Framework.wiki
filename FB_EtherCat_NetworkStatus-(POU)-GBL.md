
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_EtherCat_NetworkStatus (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Ethercat/EtherCat_NetworkStatus/FB_EtherCat_NetworkStatus.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Ethercat/EtherCat_NetworkStatus/FB_EtherCat_NetworkStatus.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Methods](#methods)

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
    }

    class FB_Base {
    }

    FB_EtherCat_NetworkStatus --|> FB_Base : extends
```

## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_EtherCat_NetworkStatus | m_Main | Method | Main method implementation |
| FB_EtherCat_NetworkStatus | p_itfConfig | Property |  |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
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

