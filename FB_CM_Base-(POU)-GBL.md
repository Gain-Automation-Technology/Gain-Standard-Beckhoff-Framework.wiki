

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# FB_CM_Base (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Base/FB_CM_Base.TcPOU](GBL/POUs/4_Control_Modules/Base/FB_CM_Base.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_CM_Base {
        +m_AddHmi()
        +m_Main()
        +p_bAlwManualCtrl
        +p_bStaEnable
        +p_eAlarmState
        +p_itfAlarmCollector
        +p_sInstancePath : FB_Base
        +i_bReqEnable : BOOL
        +i_bReqReset : BOOL
        +i_bAlwManualCtrl : BOOL
        +i_bReqSimulation : BOOL
        +i_itfAlarmCollector_Parent : ITF_AlarmCollector
    }

    class FB_BaseExt {
    }

    FB_CM_Base --|> FB_BaseExt : extends

    class ITF_CM_Base {
        <<interface>>
    }

    FB_CM_Base ..|> ITF_CM_Base : implements
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_CM_Base | m_AddHmi | Method | Method to add HMI. Returns TRUE if HMI is added. |
| FB_CM_Base | m_Main | Method | Main method of the FB |
| FB_CM_Base | p_bAlwManualCtrl | Property |  |
| FB_CM_Base | p_bStaEnable | Property |  |
| FB_CM_Base | p_eAlarmState | Property |  |
| FB_CM_Base | p_itfAlarmCollector | Property |  |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt](FB_BaseExt-%28POU%29-GBL)
## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqEnable` | `BOOL` | `FALSE` | Request to enable the module. When not enabled then all actions and alarms are disabled. |
| `i_bReqReset` | `BOOL` | `` | Request reset of all alarms. |
| `i_bAlwManualCtrl` | `BOOL` | `FALSE` | Allow manual control from HMI block |
| `i_bReqSimulation` | `BOOL` | `FALSE` | Request simulation, no hardware used/needed |
| `i_itfAlarmCollector_Parent` | `ITF_AlarmCollector` | `` | Interface of the parent alarm collector |




## Methods

<details>
<summary><strong>m_AddHmi</strong></summary>

Method to add HMI.
Returns TRUE if HMI is added.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfHmi` | `ITF_Hmi_Base` | INPUT |  |
</details>
<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
