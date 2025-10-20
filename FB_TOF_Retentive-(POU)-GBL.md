
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_TOF_Retentive (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Timers/FB_TOF_Retentive.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Timers/FB_TOF_Retentive.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class FB_TOF_Retentive {
        +m_Main()
        +p_sInstancePath : FB_Base
        +i_bIN : BOOL
        +i_bReset : BOOL
        +i_tmPT : TIME
        +q_bQ : BOOL
        +q_tmET : TIME
    }

    class FB_Base {
    }

    FB_TOF_Retentive --|> FB_Base : extends
```

## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_TOF_Retentive | m_Main | Method | Main method of the FB |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bIN` |`BOOL`| `` | Start Timer |
| `i_bReset` |`BOOL`| `` | Reset Timer |
| `i_tmPT` |`TIME`| `` | Total delay Time |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bQ` |`BOOL`| `` | Output |
| `q_tmET` |`TIME`| `` | Time count |


## Methods

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB

</details>

