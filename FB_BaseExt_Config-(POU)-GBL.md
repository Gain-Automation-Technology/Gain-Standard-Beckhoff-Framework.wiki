
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_BaseExt_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Base/_Config/FB_BaseExt_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Base/_Config/FB_BaseExt_Config.TcPOU)

## Contents

- [Class Diagram](#class-diagram)

## Class Diagram

```mermaid
classDiagram
    class FB_BaseExt_Config {
        +m_AddHmi(): BOOL
    }

    class FB_Base {
    }

    FB_BaseExt_Config --|> FB_Base : extends

    class ITF_BaseExt_Config {
        <<interface>>
    }

    FB_BaseExt_Config ..|> ITF_BaseExt_Config : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_BaseExt_Config`


