
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [GVLs](GVLs) · [GBL](GBL-library)

Source: [GBL/PARAMs/Param_System.TcGVL](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/PARAMs/Param_System.TcGVL)

# Param_System (GVL)

## Parameter Structure

```mermaid
classDiagram
    class Param_System {
        &amp;lt;&amp;lt;GVL Parameters&amp;gt;&amp;gt;
        UINT c_nMaxNrOfProgramErrors = 10
        UINT c_nMaxNrOfChilds = 100
    }

    %% Styling
    classDef paramClass fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    class Param_System paramClass
```

## Variables


| Name | Type | Init | Description | Used By |
| ---- | ---- | ---- | ----------- | ------- |
| `c_nMaxNrOfProgramErrors` |`UINT`| `10` | Maximum number of program errors written to the log-file |FB_ProgramError|
| `c_nMaxNrOfChilds` |`UINT`| `100` | Maximum number of child each function block can have |-|

