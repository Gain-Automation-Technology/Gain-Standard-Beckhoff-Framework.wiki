
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/F_bInWindow.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/F_bInWindow.TcPOU)

# F_bInWindow (FUNCTION)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)
## Class Diagram

```mermaid
classDiagram
    class F_bInWindow {
        +i_fCmdValue : LREAL
        +i_fActValue : LREAL
        +i_fWindowSize : LREAL
    }
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| i_fActValue | Input | LREAL | F_bInWindow | Actual value |
| i_fCmdValue | Input | LREAL | F_bInWindow | Commanded value |
| i_fWindowSize | Input | LREAL | F_bInWindow | Window size |


## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_fCmdValue` | `LREAL` | `` | Commanded value |
| `i_fActValue` | `LREAL` | `` | Actual value |
| `i_fWindowSize` | `LREAL` | `` | Window size |




