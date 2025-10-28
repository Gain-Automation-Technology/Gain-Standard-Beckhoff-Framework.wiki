

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL_Base-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL_Base Library</a>
	<a href="POUs-GBL_Base.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL_Base)</a>
</div>

# FB_LicenseManager (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL_Base](GBL_Base-library)

Source: [GBL_Base/POUs/1_Management_Layer/LicenseManagement/FB_LicenseManager.TcPOU](GBL_Base/POUs/1_Management_Layer/LicenseManagement/FB_LicenseManager.TcPOU)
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
    }
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_LicenseManager | FB_init | Method | Fb init |
| FB_LicenseManager | m_Main | Method | Main method implementation |
| FB_LicenseManager | p_bValid | Property |  |
| FB_LicenseManager | p_tmRemainingShutDownTime | Property |  |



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
