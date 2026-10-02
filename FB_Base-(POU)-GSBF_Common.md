[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Base/FB_Base.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/POUs/5_Auxiliary/Base/FB_Base.TcPOU)


# FB_Base (FUNCTION_BLOCK)



## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)

This FB is the Base for other FB's.

## Class Diagram
```mermaid
classDiagram
    class FB_Base {
        +p_sInstancePath : T_MaxString
        +m_Main()
    }

    class ITF_Base {
        <<interface>>
    }

    FB_Base ..|> ITF_Base : implements
```












## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_sInstancePath` | `T_MaxString` |  | Instance path of this FB. |

## Methods
<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
