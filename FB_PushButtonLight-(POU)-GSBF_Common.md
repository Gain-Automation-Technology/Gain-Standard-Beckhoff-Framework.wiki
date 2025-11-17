
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/PushButtonLight/FB_PushButtonLight.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/IO/PushButtonLight/FB_PushButtonLight.TcPOU)

# FB_PushButtonLight (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)- [Locals](#locals)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_PushButtonLight {
        +m_Main()
        +p_itfConfig
        +p_sInstancePath : FB_Base
        +i_bReqLightOn : BOOL
        +i_bReqFlashLight : BOOL
        +q_bStaInput : BOOL
        +q_bStaInputRaw : BOOL
        +q_bStaInputOsr : BOOL
        +q_bStaInputOsf : BOOL
        +q_bStaInputRawOsr : BOOL
        +q_bStaInputRawOsf : BOOL
        +s_itfConfig : ITF_PushButtonLight_Config
        +s_fbConfig : FB_PushButtonLight_Config
        +s_itfStatistics : ITF_CM_Base_Statistics
        +s_fbStatistics : FB_CM_Base_Statistics
        +s_fbPushButton : FB_DigitalInput
        +s_fbLight : FB_Light
    }

    class FB_BaseExt {
    }

    FB_PushButtonLight --|> FB_BaseExt : extends

    class ITF_PushButtonLight {
        <<interface>>
    }

    FB_PushButtonLight ..|> ITF_PushButtonLight : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| i_bReqFlashLight | Input | BOOL | FB_PushButtonLight | Request to flash light |
| i_bReqLightOn | Input | BOOL | FB_PushButtonLight | Request light on |
| m_Main | Method |  | FB_PushButtonLight | Main method of the FB |
| q_bStaInput | Output | BOOL | FB_PushButtonLight | Filtered value input (can be inverted) |
| q_bStaInputOsf | Output | BOOL | FB_PushButtonLight | one shot falling edge value input |
| q_bStaInputOsr | Output | BOOL | FB_PushButtonLight | one shot rising edge value input |
| q_bStaInputRaw | Output | BOOL | FB_PushButtonLight | Raw value input (can be inverted), without filtering |
| q_bStaInputRawOsf | Output | BOOL | FB_PushButtonLight | one shot falling edge raw value input, without filtering |
| q_bStaInputRawOsr | Output | BOOL | FB_PushButtonLight | one shot rising edge raw value input, without filtering |
| [p_itfConfig](ITF_PushButtonLight_Config-%28ITF%29-GSBF_Common) | Property | ITF_PushButtonLight_Config | FB_PushButtonLight | Gets the interface to the configuration |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt](FB_BaseExt-%28POU%29-GSBF_Common)
## Inputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_bReqLightOn` | `BOOL` | Request light on |
| `i_bReqFlashLight` | `BOOL` | Request to flash light |

## Outputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `q_bStaInput` | `BOOL` | Filtered value input (can be inverted) |
| `q_bStaInputRaw` | `BOOL` | Raw value input (can be inverted), without filtering |
| `q_bStaInputOsr` | `BOOL` | one shot rising edge value input |
| `q_bStaInputOsf` | `BOOL` | one shot falling edge value input |
| `q_bStaInputRawOsr` | `BOOL` | one shot rising edge raw value input, without filtering |
| `q_bStaInputRawOsf` | `BOOL` | one shot falling edge raw value input, without filtering |


## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_itfConfig` | [ITF_PushButtonLight_Config](ITF_PushButtonLight_Config-%28ITF%29-GSBF_Common) | Configuration struct as an interface |
| `s_fbConfig` | [FB_PushButtonLight_Config](FB_PushButtonLight_Config-%28POU%29-GSBF_Common) |  |
| `s_itfStatistics` | [ITF_CM_Base_Statistics](ITF_CM_Base_Statistics-%28ITF%29-GSBF_Common) | Statistics |
| `s_fbStatistics` | [FB_CM_Base_Statistics](FB_CM_Base_Statistics-%28POU%29-GSBF_Common) |  |
| `s_fbPushButton` | [FB_DigitalInput](FB_DigitalInput-%28POU%29-GSBF_Common) | Input Pushbutton |
| `s_fbLight` | [FB_Light](FB_Light-%28POU%29-GSBF_Common) | Output light |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_itfConfig` | `ITF_PushButtonLight_Config` | FB_PushButtonLight | Gets the interface to the configuration |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
