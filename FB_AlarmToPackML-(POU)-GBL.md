

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# FB_AlarmToPackML (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/PackML/FB_AlarmToPackML.TcPOU](GBL/POUs/5_Auxiliary/PackML/FB_AlarmToPackML.TcPOU)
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



## Relationships

### Inheritance/Extension

- Extends: `fb_base`
## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_eAlarmState` | [E_Alarm_Severity](E_Alarm_Severity-%28DUT%29-GBL) | `` | Severity statusses of all connected alarm handlers |
| `i_itfPackML_Command` | `ITF_PackML_Command` | `` |  |




