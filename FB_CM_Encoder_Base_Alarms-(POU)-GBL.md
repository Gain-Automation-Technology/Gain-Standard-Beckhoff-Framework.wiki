
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_CM_Encoder_Base_Alarms (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_Encoder_Base/_Alarms/FB_CM_Encoder_Base_Alarms.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/CM_Encoder_Base/_Alarms/FB_CM_Encoder_Base_Alarms.TcPOU)


## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_Encoder_Base_Alarms {
        +m_Main() : FB_Base
        +p_itfAlmAxis
        +p_itfAlmServoCommand
        +p_itfAlmWriteEncoderOffset
        +p_sInstancePath : FB_Base
    }

    class FB_Base {
    }

    FB_CM_Encoder_Base_Alarms --|> FB_Base : extends

    class ITF_CM_Encoder_Base_Alarms {
        <<interface>>
    }

    FB_CM_Encoder_Base_Alarms ..|> ITF_CM_Encoder_Base_Alarms : implements
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_CM_Encoder_Base_Alarms | p_itfAlmAxis | Property |  |
| FB_CM_Encoder_Base_Alarms | p_itfAlmServoCommand | Property |  |
| FB_CM_Encoder_Base_Alarms | p_itfAlmWriteEncoderOffset | Property |  |
| FB_Base | m_Main | Method | Main method of the FB |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_Encoder_Base_Alarms`


## Methods

<details>
<summary><strong>m_Main <em>(inherited from FB_Base)</em></strong></summary>

Main method of the FB

</details>

