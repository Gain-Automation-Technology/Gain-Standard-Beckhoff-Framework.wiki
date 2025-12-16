
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Filters/FB_FilterOnOffDelay.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Filters/FB_FilterOnOffDelay.TcPOU)


# FB_FilterOnOffDelay (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)

Filter the value with an on and off delay time

## Class Diagram
```mermaid
classDiagram
    class FB_FilterOnOffDelay {
        +i_bValue : BOOL
        +i_tmOnDelay : TIME
        +i_tmOffDelay : TIME
        +q_bValueFiltered : BOOL
    }
```

## 📥 Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_bValue` | `BOOL` |  | Unfiltered input value |
| `i_tmOnDelay` | `TIME` |  | Delay time on |
| `i_tmOffDelay` | `TIME` |  | Delay time off |




## 📤 Outputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `q_bValueFiltered` | `BOOL` |  | Filtered output value |






