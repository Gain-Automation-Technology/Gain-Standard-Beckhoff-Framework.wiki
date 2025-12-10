
<div style="margin-bottom: 12px;">
	<a href="GSBF_HMI-library" style="text-decoration:none;">⬅️ Back to GSBF_HMI Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_HMI](GSBF_HMI-library)

Source: [GSBF_HMI/POUs/4_Control_Modules/HMI_CM_MotorDol/HMI_CM_MotorDol.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_HMI/blob/main/GSBF_HMI/POUs/4_Control_Modules/HMI_CM_MotorDol/HMI_CM_MotorDol.TcPOU)


# HMI_CM_MotorDol (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)

This function is used to send HMI requests from the HMI to CM_MotorDol (located in GBL)

## Class Diagram
```mermaid
classDiagram
    class HMI_CM_MotorDol {
        +i_itfCM_MotorDol : ITF_CM_MotorDol
    }

    class FB_BaseExt {
    }

    HMI_CM_MotorDol --|> FB_BaseExt : extends
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_itfCM_MotorDol` | `ITF_CM_MotorDol` |  | Upgraded Interface from Control module |










