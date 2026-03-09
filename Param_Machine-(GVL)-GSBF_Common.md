
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [GVLs](GVLs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/PARAMs/Param_Machine.TcGVL](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/PARAMs/Param_Machine.TcGVL)

# Param_Machine (GVL)

## Class Diagram

```mermaid
classDiagram
    class Param_Machine {
        <<GVL Parameters>>
        BOOL c_bIOLoggerEnable = FALSE
    }

    %% Styling
    classDef paramClass fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    class Param_Machine:::paramClass
```

## Variables


| Name | Type | Init | Description | Used By |
| ---- | ---- | ---- | ----------- | ------- |
| `c_bIOLoggerEnable` |`BOOL`| `FALSE` | Write data of digital and analoge IO to the logger |FB_DigitalInput, FB_AnalogInput, FB_DigitalOutput, FB_AnalogOutput|

