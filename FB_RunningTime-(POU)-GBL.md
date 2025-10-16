
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_RunningTime (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Statistics/FB_RunningTime.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Statistics/FB_RunningTime.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class FB_RunningTime {
        +i_bCmdReset: BOOL
        +i_bStaRunning: BOOL
        +q_nRunningHours: DINT
        +q_nRunningMinutes: DINT
        +q_nRunningSeconds: DINT
        +m_Main()
        +m_AddHmi(): BOOL
    }

    class FB_Base {
    }

    FB_RunningTime --|> FB_Base : extends
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: —


## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bCmdReset` |`BOOL`| `` | Request reset running hours |
| `i_bStaRunning` |`BOOL`| `` | Status running (enable counting) |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_nRunningHours` |`DINT`| `` | Actual running hours |
| `q_nRunningMinutes` |`DINT`| `` | Actual running minuts |
| `q_nRunningSeconds` |`DINT`| `` | Actual running seconds |


## Methods

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB

</details>

