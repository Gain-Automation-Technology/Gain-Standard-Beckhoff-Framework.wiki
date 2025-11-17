
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_Motor_Base/_Config/FB_CM_Motor_Base_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_Motor_Base/_Config/FB_CM_Motor_Base_Config.TcPOU)

# FB_CM_Motor_Base_Config (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Locals](#locals)
## Class Diagram

```mermaid
classDiagram
    class FB_CM_Motor_Base_Config {
        +m_Main() : FB_Base
        +p_bCfgEnableReverse
        +p_tmCfgOutputStartDelay
        +p_tmCfgReversingDelay
        +p_tmCfgStartDelay
        +p_stCfgEventEntry : FB_CM_Base_Config
        +p_sInstancePath : FB_Base
        +s_bCfgEnableReverse : BOOL
        +s_tmCfgOutputStartDelay : TIME
        +s_tmCfgReversingDelay : TIME
        +s_tmCfgStartDelay : TIME
    }

    class FB_CM_Base_Config {
    }

    FB_CM_Motor_Base_Config --|> FB_CM_Base_Config : extends

    class ITF_CM_Motor_Base_Config {
        <<interface>>
    }

    FB_CM_Motor_Base_Config ..|> ITF_CM_Motor_Base_Config : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_Main | Method |  | [FB_Base](FB_Base-%28POU%29-GSBF_Common) | Main method of the FB |
| p_bCfgEnableReverse | Property | BOOL | FB_CM_Motor_Base_Config | Get/Set configuration |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |
| p_stCfgEventEntry | Property | TcEventEntry | [FB_CM_Base_Config](FB_CM_Base_Config-%28POU%29-GSBF_Common) | Optional. Event entry |
| p_tmCfgOutputStartDelay | Property | TIME | FB_CM_Motor_Base_Config | Get/Set configuration |
| p_tmCfgReversingDelay | Property | TIME | FB_CM_Motor_Base_Config | Get/Set configuration |
| p_tmCfgStartDelay | Property | TIME | FB_CM_Motor_Base_Config | Get/Set configuration |

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Base_Config](FB_CM_Base_Config-%28POU%29-GSBF_Common)



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_bCfgEnableReverse` | `BOOL` |  |
| `s_tmCfgOutputStartDelay` | `TIME` |  |
| `s_tmCfgReversingDelay` | `TIME` |  |
| `s_tmCfgStartDelay` | `TIME` |  |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bCfgEnableReverse` | `BOOL` | FB_CM_Motor_Base_Config | Get/Set configuration |
| `p_tmCfgOutputStartDelay` | `TIME` | FB_CM_Motor_Base_Config | Get/Set configuration |
| `p_tmCfgReversingDelay` | `TIME` | FB_CM_Motor_Base_Config | Get/Set configuration |
| `p_tmCfgStartDelay` | `TIME` | FB_CM_Motor_Base_Config | Get/Set configuration |
| `p_stCfgEventEntry` | `TcEventEntry` | FB_CM_Base_Config | Optional. Event entry |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods

<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
