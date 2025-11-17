
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/PackML/FB_AlarmToPackML.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/PackML/FB_AlarmToPackML.TcPOU)

# FB_AlarmToPackML (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)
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


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| [i_eAlarmState](E_Alarm_Severity-%28DUT%29-GSBF_Common) | Input | E_Alarm_Severity | FB_AlarmToPackML | Severity statusses of all connected alarm handlers |
| [i_itfPackML_Command](ITF_PackML_Command-%28ITF%29-GSBF_Common) | Input | ITF_PackML_Command | FB_AlarmToPackML |  |

## Relationships

### Inheritance/Extension

- Extends: `fb_base`
## Inputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_eAlarmState` | [E_Alarm_Severity](E_Alarm_Severity-%28DUT%29-GSBF_Common) | Severity statusses of all connected alarm handlers |
| `i_itfPackML_Command` | [ITF_PackML_Command](ITF_PackML_Command-%28ITF%29-GSBF_Common) |  |





