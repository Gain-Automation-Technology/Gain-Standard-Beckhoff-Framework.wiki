# FB_LicenseManager (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL_Base](GBL_Base-library)

Source: [GBL_Base/POUs/1_Management_Layer/LicenseManagement/FB_LicenseManager.TcPOU](https://github.com/Gain-Automation-Technology/GBL_Base/blob/main/GBL_Base/POUs/1_Management_Layer/LicenseManagement/FB_LicenseManager.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Outputs](#outputs)
- [Locals](#locals)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_LicenseManager {
        +q_bReqomacPackml_Stop: BOOL
        +FB_init() BOOL
        +m_Main()
        +p_bValid
        +p_tmRemainingShutDownTime
    }
```


## Related Components

This POU uses the following components:- `E_LicenseNotValidAction`- `FB_GetLicensesEx`

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bReqomacPackml_Stop` |`BOOL`| `` | Request to omac packml to go to the stop state |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bOemLicenseValid` |`BOOL`| `` | License is validated by the license manager. |
| `s_tmActionDelay` |`TIME`| `T#1H` |  |
| `s_eNotValidAction` |[E_LicenseNotValidAction](E_LicenseNotValidAction-%28DUT%29-GBL_Base)| `E_LicenseNotValidAction.Invalid` |  |
| `s_tonNotValid` |`TON`| `` | Delay timers |
| `s_tonReadLicenses` |`TON`| `` |  |
| `s_tonShutDown_WaitPackmlState` |`TON`| `` |  |
| `s_fbGetLicenses` |`FB_GetLicensesEx`| `` | Function blocks |
| `s_fbPlcStop` |`PLC_Stop`| `` |  |
| `s_fbConfig` |`TC_Config`| `` |  |
| `s_stLocalTime` |`TIMESTRUCT`| `` | year/month/day/hour/minute/second/ms |
| `s_nActSecond` |`WORD`| `` |  |
| `s_nPrevSecond` |`WORD`| `` |  |


## Methods

<details>
<summary><strong>_m_CheckOemLicense</strong> → BOOL</summary>

Check oem license

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sLicense` | `STRING(36)` | INPUT |  |

#### Returns
**BOOL**

</details>

<details>
<summary><strong>_m_CovertToGUID</strong> → GUID</summary>

Covert to guid

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sData` | `STRING(36)` | INPUT |  |

#### Returns
**GUID**

</details>

<details>
<summary><strong>FB_init</strong> → BOOL</summary>

Fb init

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `bInitRetains` | `BOOL` | INPUT |  |
| `bInCopyCode` | `BOOL` | INPUT |  |

#### Returns
**BOOL**

</details>

<details>
<summary><strong>m_Main</strong></summary>

Main method implementation

</details>

## Properties

<details>
<summary><strong>p_bValid</strong></summary>

```st
PROPERTY p_bValid : BOOL
```

</details>

<details>
<summary><strong>p_tmRemainingShutDownTime</strong></summary>

```st
PROPERTY p_tmRemainingShutDownTime : TIME
```

</details>

