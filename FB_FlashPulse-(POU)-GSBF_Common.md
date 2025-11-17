
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Timers/FB_FlashPulse.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Timers/FB_FlashPulse.TcPOU)

# FB_FlashPulse (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)- [Locals](#locals)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_FlashPulse {
        +m_Main()
        +p_sInstancePath : FB_Base
        +i_bEnable : BOOL
        +i_tmON : TIME
        +i_tmOFF : TIME
        +q_bStaActive : BOOL
        +q_bStaActiveOsr : BOOL
        +s_tonOn : TON
        +s_tonOff : TON
    }

    class FB_Base {
    }

    FB_FlashPulse --|> FB_Base : extends
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| i_bEnable | Input | BOOL | FB_FlashPulse | Enable |
| i_tmOFF | Input | TIME | FB_FlashPulse | Time Q = FALSE |
| i_tmON | Input | TIME | FB_FlashPulse | Time Q = TRUE |
| m_Main | Method |  | FB_FlashPulse | Main method of the FB |
| q_bStaActive | Output | BOOL | FB_FlashPulse | Output pulse on. |
| q_bStaActiveOsr | Output | BOOL | FB_FlashPulse | One shot rising at pulse on. |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GSBF_Common)
## Inputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_bEnable` | `BOOL` | Enable |
| `i_tmON` | `TIME` | Time Q = TRUE |
| `i_tmOFF` | `TIME` | Time Q = FALSE |

## Outputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `q_bStaActive` | `BOOL` | Output pulse on. |
| `q_bStaActiveOsr` | `BOOL` | One shot rising at pulse on. |


## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_tonOn` | `TON` |  |
| `s_tonOff` | `TON` |  |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
