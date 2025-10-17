
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_CM_ServoAX5000_Hardware (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_ServoAX5000/_Hardware/FB_CM_ServoAX5000_Hardware.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/CM_ServoAX5000/_Hardware/FB_CM_ServoAX5000_Hardware.TcPOU)


## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_ServoAX5000_Hardware {
        +m_Main() : FB_Base
        +p_itfDtReference
        +p_nActTorque
        +p_nDriveDiagCode
        +p_nSetTorque
        +p_sInstancePath : FB_Base
    }

    class FB_Base {
    }

    FB_CM_ServoAX5000_Hardware --|> FB_Base : extends

    class ITF_CM_ServoAX5000_Hardware {
        <<interface>>
    }

    FB_CM_ServoAX5000_Hardware ..|> ITF_CM_ServoAX5000_Hardware : implements
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_CM_ServoAX5000_Hardware | p_itfDtReference | Property |  |
| FB_CM_ServoAX5000_Hardware | p_nActTorque | Property |  |
| FB_CM_ServoAX5000_Hardware | p_nDriveDiagCode | Property |  |
| FB_CM_ServoAX5000_Hardware | p_nSetTorque | Property |  |
| FB_Base | m_Main | Method | Main method of the FB |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_ServoAX5000_Hardware`


## Methods

<details>
<summary><strong>m_Main <em>(inherited from FB_Base)</em></strong></summary>

Main method of the FB

</details>

