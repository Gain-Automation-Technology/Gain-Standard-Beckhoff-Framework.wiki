

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# FB_DigitalInput (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/DigitalInput/FB_DigitalInput.TcPOU](GBL/POUs/5_Auxiliary/IO/DigitalInput/FB_DigitalInput.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_DigitalInput {
        +m_Filter()
        +m_Main()
        +m_Simulation()
        +p_bStaValue
        +p_bStaValueOsf
        +p_bStaValueOsr
        +p_bStaValueRaw
        +p_bStaValueRawOsf
        +p_bStaValueRawOsr
        +p_itfConfig
        +p_sInstancePath : FB_Base
    }

    class FB_BaseExt {
    }

    FB_DigitalInput --|> FB_BaseExt : extends

    class ITF_DigitalInput {
        <<interface>>
    }

    FB_DigitalInput ..|> ITF_DigitalInput : implements
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_DigitalInput | m_Filter | Method | Filter the input value by shift, on-delay and off-delay times  Returns filtered value  NOTE: When the Shift time is set to, for example, 60s, then only the first osr and osf signal during the shift time is used.  The other osr and osf signals during the 60s are ignored! Loss of signals is possible! |
| FB_DigitalInput | m_Main | Method | Main method of the FB |
| FB_DigitalInput | m_Simulation | Method | Method to turn the simulation on and set simulation value with i_bValue. Returns TRUE if simulation is turned ON. |
| FB_DigitalInput | p_bStaValue | Property |  |
| FB_DigitalInput | p_bStaValueOsf | Property |  |
| FB_DigitalInput | p_bStaValueOsr | Property |  |
| FB_DigitalInput | p_bStaValueRaw | Property |  |
| FB_DigitalInput | p_bStaValueRawOsf | Property |  |
| FB_DigitalInput | p_bStaValueRawOsr | Property |  |
| FB_DigitalInput | p_itfConfig | Property |  |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt](FB_BaseExt-%28POU%29-GBL)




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
| `i_bSimulate` | `BOOL` | INPUT |  |
| `i_bValue` | `BOOL` | INPUT |  |
</details>
