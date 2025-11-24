
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/PackML/FB_AlarmToPackML.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/PackML/FB_AlarmToPackML.TcPOU)


# FB_AlarmToPackML (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [InOuts](#inouts)
- [Properties](#properties)
- [Methods](#methods)

Function to convert alarm state(s) to PackML actions

## Class Diagram
```mermaid
classDiagram
    class FB_AlarmToPackML {
        +i_eAlarmState : E_Alarm_Severity
        +i_itfPackML_Command : ITF_PackML_Command
    }

    class fb_base {
    }

    FB_AlarmToPackML --|> fb_base : extends
```





## Inputs
| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_eAlarmState` | `E_Alarm_Severity` | Severity statusses of all connected alarm handlers |
| `i_itfPackML_Command` | `ITF_PackML_Command` |  |






