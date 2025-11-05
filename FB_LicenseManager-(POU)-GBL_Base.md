
<div style="margin-bottom: 12px;">
	<a href="GBL_Base-library" style="text-decoration:none;">⬅️ Back to GBL_Base Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL_Base](GBL_Base-library)

Source: [GBL_Base/POUs/1_Management_Layer/LicenseManagement/FB_LicenseManager.TcPOU](https://github.com/Gain-Automation-Technology/GBL_Base/blob/main/GBL_Base/POUs/1_Management_Layer/LicenseManagement/FB_LicenseManager.TcPOU)

# FB_LicenseManager (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Outputs](#outputs)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_LicenseManager {
        +FB_init()
        +m_Main()
        +p_bValid
        +p_tmRemainingShutDownTime
        +q_bReqomacPackml_Stop : BOOL
        +s_bOemLicenseValid : BOOL
        +s_tmActionDelay : TIME
        +s_eNotValidAction : E_LicenseNotValidAction
        +s_tonNotValid : TON
        +s_tonReadLicenses : TON
        +s_tonShutDown_WaitPackmlState : TON
        +s_fbGetLicenses : FB_GetLicensesEx
        +s_fbPlcStop : PLC_Stop
        +s_fbConfig : TC_Config
        +s_stLocalTime : TIMESTRUCT
        +s_nActSecond : WORD
        +s_nPrevSecond : WORD
    }
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| FB_init | Method | BOOL | FB_LicenseManager | Fb init |
| m_Main | Method |  | FB_LicenseManager | Main method implementation |
| q_bReqomacPackml_Stop | Output | BOOL | FB_LicenseManager | Request to omac packml to go to the stop state |
| p_bValid | Property | BOOL | FB_LicenseManager |  |
| p_tmRemainingShutDownTime | Property | TIME | FB_LicenseManager |  |



## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bReqomacPackml_Stop` | `BOOL` | `` | Request to omac packml to go to the stop state |



## Methods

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
