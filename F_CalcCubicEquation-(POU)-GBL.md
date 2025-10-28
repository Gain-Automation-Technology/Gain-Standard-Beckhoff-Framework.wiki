

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# F_CalcCubicEquation (FUNCTION)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Calc Math/F_CalcCubicEquation.TcPOU](GBL/POUs/5_Auxiliary/Calc%20Math/F_CalcCubicEquation.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)
## Class Diagram

```mermaid
classDiagram
    class F_CalcCubicEquation {
        +i_fa : LREAL
        +i_fb : LREAL
        +i_fc : LREAL
        +i_fd : LREAL
        +q_stx : ST_ComplexValue
        +q_stx2 : ST_ComplexValue
        +q_stx3 : ST_ComplexValue
    }
```




## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_fa` | `LREAL` | `` |  |
| `i_fb` | `LREAL` | `` |  |
| `i_fc` | `LREAL` | `` |  |
| `i_fd` | `LREAL` | `` |  |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_stx` | [ST_ComplexValue](ST_ComplexValue-%28DUT%29-GBL) | `` |  |
| `q_stx2` | [ST_ComplexValue](ST_ComplexValue-%28DUT%29-GBL) | `` |  |
| `q_stx3` | [ST_ComplexValue](ST_ComplexValue-%28DUT%29-GBL) | `` |  |



