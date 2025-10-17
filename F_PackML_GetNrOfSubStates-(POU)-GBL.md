[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/PackML/F_PackML_GetNrOfSubStates.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/PackML/F_PackML_GetNrOfSubStates.TcPOU)

# F_PackML_GetNrOfSubStates (FUNCTION)

## Class Diagram

```mermaid
classDiagram
    class F_PackML_GetNrOfSubStates {
        +i_eState
    }
```

## Total Members Overview

| Name | Type | Member Type | Description |
| ---- | ---- | ----------- | ----------- |
| `i_eState` |`E_PackML_State`| Input |  |

## Declaration

```st
FUNCTION F_PackML_GetNrOfSubStates : INT
VAR_INPUT
	i_eState	: E_PackML_State;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_eState` | [E_PackML_State](E_PackML_State-%28DUT%29-GBL) | `` |  |
