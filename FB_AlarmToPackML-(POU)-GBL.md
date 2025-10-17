
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_AlarmToPackML (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/PackML/FB_AlarmToPackML.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/PackML/FB_AlarmToPackML.TcPOU)


## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)

## Class Diagram

```mermaid
classDiagram
    class FB_AlarmToPackML {
    }

    class fb_base {
    }

    FB_AlarmToPackML --|> fb_base : extends
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|

## Relationships

### Inheritance/Extension

- Extends: `fb_base`
### Interfaces/Implements

- Implements: —


## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_eAlarmState` |[E_Alarm_Severity](E_Alarm_Severity-%28DUT%29-GBL)| `` | Severity statusses of all connected alarm handlers |
| `i_itfPackML_Command` |`ITF_PackML_Command`| `` |  |


