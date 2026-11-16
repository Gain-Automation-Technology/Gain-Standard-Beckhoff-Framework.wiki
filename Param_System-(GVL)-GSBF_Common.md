
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [GVLs](GVLs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/PARAMs/Param_System.TcGVL](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/PARAMs/Param_System.TcGVL)

# Param_System (GVL)

## Class Diagram

```mermaid
classDiagram
    class Param_System {
        <<GVL Parameters>>
        UINT c_nMaxNrOfProgramErrors = 10
        UINT c_nMaxNrOfChilds = 100
        BOOL c_bEnableLinkChecks = FALSE
        BOOL c_bEnablePopupAtProgrammError = FALSE
    }

    %% Styling
    classDef paramClass fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    class Param_System:::paramClass
```

## Variables


| Name | Type | Init | Description | Used By |
| ---- | ---- | ---- | ----------- | ------- |
| `c_nMaxNrOfProgramErrors` |`UINT`| `10` | Maximum number of program errors written to the log-file |FB_ProgramError|
| `c_nMaxNrOfChilds` |`UINT`| `100` | Maximum number of child each function block can have |-|
| `c_bEnableLinkChecks` |`BOOL`| `FALSE` | Enable programm errors at missing hardware links |FB_CM_ServoEL72xx_Hardware, FB_CM_ServoAX8000_Hardware, FB_CM_ServoAX5000_Hardware, FB_CM_ServoStepper_Hardware|
| `c_bEnablePopupAtProgrammError` |`BOOL`| `FALSE` | Show a Twincat popup at a programm error |FB_ProgramError|

