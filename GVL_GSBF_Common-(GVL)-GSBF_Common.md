[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/GVLs/GVL_GSBF_Common.TcGVL](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/GVLs/GVL_GSBF_Common.TcGVL)


# GVL_GSBF_Common (GVL)

## Class Diagram

```mermaid
classDiagram
    class GVL_GSBF_Common {
        <<GVL Parameters>>
        FB_System g_fbSystem
        FB_ProgramError g_fbProgramError
        INT g_nLanguageId = 1033
    }

    %% Styling
    classDef paramClass fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    class GVL_GSBF_Common:::paramClass
```

## Variables

| Name | Type | Init | Description | Used By |
| ---- | ---- | ---- | ----------- | ------- |
| `g_fbSystem` |[FB_System](FB_System-%28POU%29-GSBF_Common)| `` | System variables like clock, triggers, etc. |-|
| `g_fbProgramError` |[FB_ProgramError](FB_ProgramError-%28POU%29-GSBF_Common)| `` | Some programerror is activated. See Twincat output for details |-|
| `g_nLanguageId` |`INT`| `1033` | Translation id, can be used to get eventtranslation |-|

