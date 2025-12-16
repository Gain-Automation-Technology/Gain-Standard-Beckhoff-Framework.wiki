
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Filters/FB_FilterShifting_SinglePulse.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Filters/FB_FilterShifting_SinglePulse.TcPOU)


# FB_FilterShifting_SinglePulse (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)

Filter the value by shifting the signal in time

## Class Diagram
```mermaid
classDiagram
    class FB_FilterShifting_SinglePulse {
        +i_bValue : BOOL
        +i_tmShift : TIME
        +q_bValueFiltered : BOOL
    }
```

## 📥 Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_bValue` | `BOOL` |  | Unfiltered input value |
| `i_tmShift` | `TIME` |  | Signal shift time |




## 📤 Outputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `q_bValueFiltered` | `BOOL` |  | Filtered output value |






