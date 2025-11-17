
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/_Alarms/FB_CM_MotorDol_Alarms.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/_Alarms/FB_CM_MotorDol_Alarms.TcPOU)

# FB_CM_MotorDol_Alarms (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Locals](#locals)
## Class Diagram

```mermaid
classDiagram
    class FB_CM_MotorDol_Alarms {
        +m_Main() : FB_Base
        +p_itfAlmFeedbackFwd
        +p_itfAlmFeedbackRev
        +p_itfAlmThermal
        +p_sInstancePath : FB_Base
        +s_fbAlmThermal : FB_AlarmHandler
        +s_fbAlmFeedbackFwd : FB_AlarmHandler
        +s_fbAlmFeedbackRev : FB_AlarmHandler
    }

    class FB_Base {
    }

    FB_CM_MotorDol_Alarms --|> FB_Base : extends

    class ITF_CM_MotorDol_Alarms {
        <<interface>>
    }

    FB_CM_MotorDol_Alarms ..|> ITF_CM_MotorDol_Alarms : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_Main | Method |  | [FB_Base](FB_Base-%28POU%29-GSBF_Common) | Main method of the FB |
| [p_itfAlmFeedbackFwd](ITF_AlarmHandler-%28ITF%29-GSBF_Common) | Property | ITF_AlarmHandler | FB_CM_MotorDol_Alarms | Get/Set alarm interface |
| [p_itfAlmFeedbackRev](ITF_AlarmHandler-%28ITF%29-GSBF_Common) | Property | ITF_AlarmHandler | FB_CM_MotorDol_Alarms | Get/Set alarm interface |
| [p_itfAlmThermal](ITF_AlarmHandler-%28ITF%29-GSBF_Common) | Property | ITF_AlarmHandler | FB_CM_MotorDol_Alarms | Get/Set alarm interface |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GSBF_Common)



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_fbAlmThermal` | [FB_AlarmHandler](FB_AlarmHandler-%28POU%29-GSBF_Common) |  |
| `s_fbAlmFeedbackFwd` | [FB_AlarmHandler](FB_AlarmHandler-%28POU%29-GSBF_Common) |  |
| `s_fbAlmFeedbackRev` | [FB_AlarmHandler](FB_AlarmHandler-%28POU%29-GSBF_Common) |  |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_itfAlmFeedbackFwd` | `ITF_AlarmHandler` | FB_CM_MotorDol_Alarms | Get/Set alarm interface |
| `p_itfAlmFeedbackRev` | `ITF_AlarmHandler` | FB_CM_MotorDol_Alarms | Get/Set alarm interface |
| `p_itfAlmThermal` | `ITF_AlarmHandler` | FB_CM_MotorDol_Alarms | Get/Set alarm interface |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods

<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
