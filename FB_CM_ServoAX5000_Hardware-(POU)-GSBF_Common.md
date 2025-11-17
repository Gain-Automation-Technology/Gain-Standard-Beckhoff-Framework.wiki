
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoAX5000/_Hardware/FB_CM_ServoAX5000_Hardware.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoAX5000/_Hardware/FB_CM_ServoAX5000_Hardware.TcPOU)

# FB_CM_ServoAX5000_Hardware (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Locals](#locals)- [Methods](#methods)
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
        +s_DtReference : FB_DigitalInput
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

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_Main | Method |  | [FB_Base](FB_Base-%28POU%29-GSBF_Common) | Main method of the FB |
| [p_itfDtReference](ITF_DigitalInput-%28ITF%29-GSBF_Common) | Property | ITF_DigitalInput | FB_CM_ServoAX5000_Hardware | Get/Set hardware interface |
| p_nActTorque | Property | INT | FB_CM_ServoAX5000_Hardware | Get the actual torque the hardware |
| p_nDriveDiagCode | Property | UDINT | FB_CM_ServoAX5000_Hardware | Get the drive diagnose from the hardware |
| p_nSetTorque | Property | INT | FB_CM_ServoAX5000_Hardware | Get the actual torque the hardware |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GSBF_Common)



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_DtReference` | [FB_DigitalInput](FB_DigitalInput-%28POU%29-GSBF_Common) |  |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_itfDtReference` | `ITF_DigitalInput` | FB_CM_ServoAX5000_Hardware | Get/Set hardware interface |
| `p_nActTorque` | `INT` | FB_CM_ServoAX5000_Hardware | Get the actual torque the hardware |
| `p_nDriveDiagCode` | `UDINT` | FB_CM_ServoAX5000_Hardware | Get the drive diagnose from the hardware |
| `p_nSetTorque` | `INT` | FB_CM_ServoAX5000_Hardware | Get the actual torque the hardware |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods

<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
