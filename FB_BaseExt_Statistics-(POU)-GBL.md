
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_BaseExt_Statistics (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Base/_Statistics/FB_BaseExt_Statistics.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Base/_Statistics/FB_BaseExt_Statistics.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class FB_BaseExt_Statistics {
        +m_Reset()
        +m_AddHmi(): BOOL
    }

    class FB_Base {
    }

    FB_BaseExt_Statistics --|> FB_Base : extends

    class ITF_BaseExt_Statistics {
        <<interface>>
    }

    FB_BaseExt_Statistics ..|> ITF_BaseExt_Statistics : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_BaseExt_Statistics`


## Methods

<details>
<summary><strong>m_Reset</strong></summary>

Reset state

</details>

