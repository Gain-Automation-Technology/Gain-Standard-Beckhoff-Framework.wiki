
<div style="margin-bottom: 12px;">
	<a href="GSBF_License-library" style="text-decoration:none;">⬅️ Back to GSBF_License Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_License](GSBF_License-library)

Source: [GSBF_License/POUs/1_Management_Layer/LicenseManagement/FB_LicenseManager.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_License/blob/main/GSBF_License/POUs/1_Management_Layer/LicenseManagement/FB_LicenseManager.TcPOU)


# FB_LicenseManager (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [InOuts](#inouts)
- [Properties](#properties)
- [Methods](#methods)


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







## Outputs
| Name | Type | Description |
| ---- | ---- | ----------- |
| `q_bReqomacPackml_Stop` | `BOOL` | Request to omac packml to go to the stop state |



## Properties
| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bValid` | `BOOL` | FB_LicenseManager |  |
| `p_tmRemainingShutDownTime` | `TIME` | FB_LicenseManager |  |

## Methods
<details>
<summary><strong>FB_init</strong> → BOOL</summary>

Fb init
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `bInitRetains` | `BOOL` | INPUT | if TRUE, the retain variables are initialized (warm start / cold start) |
| `bInCopyCode` | `BOOL` | INPUT | if TRUE, the instance afterwards gets moved into the copy code (online change) |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_Main</strong></summary>

Main method implementation
</details>
