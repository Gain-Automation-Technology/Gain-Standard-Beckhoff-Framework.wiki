
<div style="margin-bottom: 12px;">
	<a href="GSBF_HMI-library" style="text-decoration:none;">⬅️ Back to GSBF_HMI Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_HMI](GSBF_HMI-library)

Source: [GSBF_HMI/POUs/4_Control_Modules/HMI_CM_MotorDol/HMI_CM_MotorDol.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_HMI/blob/main/GSBF_HMI/POUs/4_Control_Modules/HMI_CM_MotorDol/HMI_CM_MotorDol.TcPOU)


# HMI_CM_MotorDol (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Methods](#methods)

This function is used to send HMI requests from the HMI to CM_MotorDol (located in GBL)

## Class Diagram
```mermaid
classDiagram
    class HMI_CM_MotorDol {
        +m_HmiControl()
        +m_HmiUpdateStates()
    }

    class FB_HMI_Base {
    }

    HMI_CM_MotorDol --|> FB_HMI_Base : extends
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_itfModule` | `` | FB_HMI_Base | Interface of the linked CM, EM, unit or other function which has ITF_Hmi_ModuleBase implemented |










## Methods
<details>
<summary><strong>m_HmiControl</strong></summary>

Hmi control
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bAlwControl` | `BOOL` | INPUT |  |
</details>
<details>
<summary><strong>m_HmiUpdateStates</strong></summary>

Hmi update states
</details>
