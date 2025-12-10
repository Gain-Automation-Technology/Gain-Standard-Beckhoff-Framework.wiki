
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/DigitalInput/FB_DigitalInput.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/IO/DigitalInput/FB_DigitalInput.TcPOU)


# FB_DigitalInput (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Properties](#properties)
- [Methods](#methods)

This functionblock reads in the digital input
The Function can invert and filters (on- and off-delay times) to the digital input according to the configuration (ST_DigitalInput_Config). 
It also gives One Shot Rising (OSR) and One Shot Falling (OSF) as output, filtered and unfiltered. 
Locally, simulation value can be set to overwrite the hardware value

## Class Diagram
```mermaid
classDiagram
    class FB_DigitalInput {
        +i_bReqEnableHmiControls : BOOL [FB_BaseExt]
        +p_bStaValue : BOOL
        +p_bStaValueOsf : BOOL
        +p_bStaValueOsr : BOOL
        +p_bStaValueRaw : BOOL
        +p_bStaValueRawOsf : BOOL
        +p_bStaValueRawOsr : BOOL
        +p_itfConfig : ITF_DigitalInput_Config
        +p_bEnableHmiControls : BOOL [FB_BaseExt]
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_Filter()
        +m_Force()
        +m_Main()
        +m_Simulation()
    }

    class FB_BaseExt {
    }

    FB_DigitalInput --|> FB_BaseExt : extends

    class ITF_DigitalInput {
        <<interface>>
    }

    FB_DigitalInput ..|> ITF_DigitalInput : implements
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_bReqEnableHmiControls` | `BOOL` | FB_BaseExt | Allow manual control from HMI block |









## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bStaValue` | `BOOL` |  | Filtered value input (can be inverted) |
| `p_bStaValueOsf` | `BOOL` |  | Filtered value input (can be inverted) one shot falling edge value input |
| `p_bStaValueOsr` | `BOOL` |  | Filtered value input (can be inverted) one shot rising edge value input |
| `p_bStaValueRaw` | `BOOL` |  | Unfiltered value input (can be inverted) |
| `p_bStaValueRawOsf` | `BOOL` |  | Unfiltered value input (can be inverted) one shot falling edge raw value input |
| `p_bStaValueRawOsr` | `BOOL` |  | Unfiltered value input (can be inverted) one shot rising edge raw value input |
| `p_itfConfig` | `ITF_DigitalInput_Config` |  | Gets the interface to the configuration |
| `p_bEnableHmiControls` | `BOOL` | FB_BaseExt |  |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods
<details>
<summary><strong>m_Filter</strong></summary>

Filter the input value by shift, on-delay and off-delay times 
Returns filtered value 
NOTE: When the Shift time is set to, for example, 60s, then only the first osr and osf signal during the shift time is used. 
The other osr and osf signals during the 60s are ignored! Loss of signals is possible!
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bValue` | `BOOL` | INPUT |  |
</details>
<details>
<summary><strong>m_Force</strong></summary>

Method to turn the forcing on and set force value with i_bValue, overrules simulation mode.
Returns TRUE if forcing is turned ON.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bForce` | `BOOL` | INPUT | Set in force mode |
| `i_bValue` | `BOOL` | INPUT | force value |
</details>
<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
<details>
<summary><strong>m_Simulation</strong></summary>

Method to turn the simulation on and set simulation value with i_bValue.
Returns TRUE if simulation is turned ON.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bSimulate` | `BOOL` | INPUT | Set in simulation mode |
| `i_bValue` | `BOOL` | INPUT | Simulation value |
</details>
