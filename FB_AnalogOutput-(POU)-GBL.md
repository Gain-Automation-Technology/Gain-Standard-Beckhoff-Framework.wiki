
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_AnalogOutput (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/AnalogOutput/FB_AnalogOutput.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/AnalogOutput/FB_AnalogOutput.TcPOU)


## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class FB_AnalogOutput {
        +m_ForceOff()
        +m_ForceOn()
        +m_Main()
        +p_fStaValueRaw
        +p_fValue
        +p_itfConfig
        +p_sInstancePath : FB_Base
    }

    class FB_BaseExt {
    }

    FB_AnalogOutput --|> FB_BaseExt : extends

    class ITF_AnalogOutput {
        <<interface>>
    }

    FB_AnalogOutput ..|> ITF_AnalogOutput : implements
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_AnalogOutput | m_ForceOff | Method | Turn force value off and reset the force value. Returns TRUE if forcing is not turned off. |
| FB_AnalogOutput | m_ForceOn | Method | Turn force value on and set the value with i_fValue. Returns TRUE if forcing is turned on. |
| FB_AnalogOutput | m_Main | Method | Main method of the FB |
| FB_AnalogOutput | p_fStaValueRaw | Property |  |
| FB_AnalogOutput | p_fValue | Property |  |
| FB_AnalogOutput | p_itfConfig | Property |  |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt](FB_BaseExt-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_AnalogOutput`


## Methods

<details>
<summary><strong>m_ForceOff</strong></summary>

Turn force value off and reset the force value.
Returns TRUE if forcing is not turned off.

</details>

<details>
<summary><strong>m_ForceOn</strong></summary>

Turn force value on and set the value with i_fValue.
Returns TRUE if forcing is turned on.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_fValue` | `LREAL` | INPUT |  |

</details>

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB

</details>

