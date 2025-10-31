
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Base/FB_Base.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Base/FB_Base.TcPOU)

# FB_Base (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_Base {
        +m_Main()
        +p_sInstancePath
        +s_bInitDone : BOOL
        +s_fbInstancePath : FB_ReadInstanceName
    }

    class ITF_Base {
        <<interface>>
    }

    FB_Base ..|> ITF_Base : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_Main | Method |  | FB_Base | Main method of the FB |
| p_sInstancePath | Property | = &#39;call&#39;} | FB_Base |  |

## Relationships

### Inheritance/Extension






## Methods

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
