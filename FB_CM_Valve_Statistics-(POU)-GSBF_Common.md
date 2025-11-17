
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve/_Statistics/FB_CM_Valve_Statistics.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve/_Statistics/FB_CM_Valve_Statistics.TcPOU)

# FB_CM_Valve_Statistics (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Locals](#locals)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_CM_Valve_Statistics {
        +m_Reset()
        +m_SetMoveOffTime()
        +m_SetMoveOnTime()
        +m_IncOff() : FB_CM_Valve_Base_Statistics
        +m_IncOn() : FB_CM_Valve_Base_Statistics
        +m_IncRelease() : FB_CM_Valve_Base_Statistics
        +m_IncCntFaults() : FB_CM_Base_Statistics
        +m_Main() : FB_Base
        +p_tmMoveOffTime
        +p_tmMoveOnTime
        +p_nCntOff : FB_CM_Valve_Base_Statistics
        +p_nCntOn : FB_CM_Valve_Base_Statistics
        +p_nCntRelease : FB_CM_Valve_Base_Statistics
        +p_nCntFaults : FB_CM_Base_Statistics
        +p_sInstancePath : FB_Base
        +s_tmMoveOffTime : TIME
        +s_tmMoveOnTime : TIME
    }

    class FB_CM_Valve_Base_Statistics {
    }

    FB_CM_Valve_Statistics --|> FB_CM_Valve_Base_Statistics : extends

    class ITF_CM_Valve_Statistics {
        <<interface>>
    }

    FB_CM_Valve_Statistics ..|> ITF_CM_Valve_Statistics : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_IncCntFaults | Method |  | [FB_CM_Base_Statistics](FB_CM_Base_Statistics-%28POU%29-GSBF_Common) | Inc cnt faults |
| m_IncOff | Method |  | [FB_CM_Valve_Base_Statistics](FB_CM_Valve_Base_Statistics-%28POU%29-GSBF_Common) | Inc off |
| m_IncOn | Method |  | [FB_CM_Valve_Base_Statistics](FB_CM_Valve_Base_Statistics-%28POU%29-GSBF_Common) | Inc on |
| m_IncRelease | Method |  | [FB_CM_Valve_Base_Statistics](FB_CM_Valve_Base_Statistics-%28POU%29-GSBF_Common) | Inc release |
| m_Main | Method |  | [FB_Base](FB_Base-%28POU%29-GSBF_Common) | Main method of the FB |
| m_Reset | Method |  | FB_CM_Valve_Statistics | Reset state |
| m_SetMoveOffTime | Method |  | FB_CM_Valve_Statistics | Set move off time |
| m_SetMoveOnTime | Method |  | FB_CM_Valve_Statistics | Set move on time |
| p_nCntFaults | Property | ULINT | [FB_CM_Base_Statistics](FB_CM_Base_Statistics-%28POU%29-GSBF_Common) | Get/Set configuration |
| p_nCntOff | Property | ULINT | [FB_CM_Valve_Base_Statistics](FB_CM_Valve_Base_Statistics-%28POU%29-GSBF_Common) |  |
| p_nCntOn | Property | ULINT | [FB_CM_Valve_Base_Statistics](FB_CM_Valve_Base_Statistics-%28POU%29-GSBF_Common) |  |
| p_nCntRelease | Property | ULINT | [FB_CM_Valve_Base_Statistics](FB_CM_Valve_Base_Statistics-%28POU%29-GSBF_Common) |  |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |
| p_tmMoveOffTime | Property | TIME | FB_CM_Valve_Statistics |  |
| p_tmMoveOnTime | Property | TIME | FB_CM_Valve_Statistics |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Valve_Base_Statistics](FB_CM_Valve_Base_Statistics-%28POU%29-GSBF_Common)



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_tmMoveOffTime` | `TIME` | The duration for the cylinder to reach ON position of the last movement |
| `s_tmMoveOnTime` | `TIME` | The duration for the cylinder to reach OFF position of the last movement |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_tmMoveOffTime` | `TIME` | FB_CM_Valve_Statistics |  |
| `p_tmMoveOnTime` | `TIME` | FB_CM_Valve_Statistics |  |
| `p_nCntOff` | `ULINT` | FB_CM_Valve_Base_Statistics |  |
| `p_nCntOn` | `ULINT` | FB_CM_Valve_Base_Statistics |  |
| `p_nCntRelease` | `ULINT` | FB_CM_Valve_Base_Statistics |  |
| `p_nCntFaults` | `ULINT` | FB_CM_Base_Statistics | Get/Set configuration |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods

<details>
<summary><strong>m_Reset</strong></summary>

Reset state
</details>
<details>
<summary><strong>m_SetMoveOffTime</strong></summary>

Set move off time
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_tmTime` | `TIME` | INPUT |  |
</details>
<details>
<summary><strong>m_SetMoveOnTime</strong></summary>

Set move on time
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_tmTime` | `TIME` | INPUT |  |
</details>
<details>
<summary><strong>m_IncOff <em>(inherited from <a href="FB_CM_Valve_Base_Statistics-%28POU%29-GSBF_Common">FB_CM_Valve_Base_Statistics</a>)</em></strong></summary>

Inc off
</details>
<details>
<summary><strong>m_IncOn <em>(inherited from <a href="FB_CM_Valve_Base_Statistics-%28POU%29-GSBF_Common">FB_CM_Valve_Base_Statistics</a>)</em></strong></summary>

Inc on
</details>
<details>
<summary><strong>m_IncRelease <em>(inherited from <a href="FB_CM_Valve_Base_Statistics-%28POU%29-GSBF_Common">FB_CM_Valve_Base_Statistics</a>)</em></strong></summary>

Inc release
</details>
<details>
<summary><strong>m_IncCntFaults <em>(inherited from <a href="FB_CM_Base_Statistics-%28POU%29-GSBF_Common">FB_CM_Base_Statistics</a>)</em></strong></summary>

Inc cnt faults
</details>
<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
