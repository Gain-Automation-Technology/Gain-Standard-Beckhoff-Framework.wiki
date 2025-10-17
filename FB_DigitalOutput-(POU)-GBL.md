
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_DigitalOutput (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/DigitalOutput/FB_DigitalOutput.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/DigitalOutput/FB_DigitalOutput.TcPOU)


## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class FB_DigitalOutput {
        +m_ForceOff()
        +m_ForceOn()
        +m_Main()
        +p_bValue
        +p_itfConfig
        +p_sInstancePath : FB_Base
    }

    class FB_BaseExt {
    }

    FB_DigitalOutput --|> FB_BaseExt : extends

    class ITF_DigitalOutput {
        <<interface>>
    }

    FB_DigitalOutput ..|> ITF_DigitalOutput : implements
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_DigitalOutput | m_ForceOff | Method | Turn force value off and reset the force value. Returns TRUE if forcing is not turned off. |
| FB_DigitalOutput | m_ForceOn | Method | Turn force value on and set the value with i_bValue. Returns TRUE if forcing is turned on. |
| FB_DigitalOutput | m_Main | Method | Main method of the FB |
| FB_DigitalOutput | p_bValue | Property |  |
| FB_DigitalOutput | p_itfConfig | Property |  |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt](FB_BaseExt-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_DigitalOutput`


## Methods

<details>
<summary><strong>m_ForceOff</strong></summary>

Turn force value off and reset the force value.
Returns TRUE if forcing is not turned off.

</details>

<details>
<summary><strong>m_ForceOn</strong></summary>

Turn force value on and set the value with i_bValue.
Returns TRUE if forcing is turned on.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bValue` | `BOOL` | INPUT |  |

</details>

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB

</details>

