[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Calc Motion Functions/F_fCalcFloorModuloPosition.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Calc%20Motion%20Functions/F_fCalcFloorModuloPosition.TcPOU)

# F_fCalcFloorModuloPosition (FUNCTION)

## Class Diagram

```mermaid
classDiagram
    class F_fCalcFloorModuloPosition {
        +i_fActualPosition
        +i_fMod
    }
```

## Total Members Overview

| Name | Type | Member Type | Description |
| ---- | ---- | ----------- | ----------- |
| `i_fActualPosition` |`LREAL`| Input |  |
| `i_fMod` |`LREAL`| Input |  |

## Description

Calculate the floor position of the current modulo turn.
This can be used to calculate the absolute floor position of a modulo servo axis
The calculation shifts the jitter around the completed modulo turn to half way the modulo turn, 
this to increase the acurrancy for calculating the number of complete moved modulo turns.
Return value is the closest complete modulo position (a multiple of i_fMod)
Formula:
F_fCalcCompleteModuloPosition := FLOOR((i_fActualPosition+(0.5*i_fMod))/i_fMod)*i_fMod
Example:
A 360 deg modulo axis:
A completed modulo turn is when the position is a multiple of 360.
F_fOffsetPos := FLOOR((i_fActualPosition+180)/360)*360
i_fActualPosition := 179 => 0
i_fActualPosition := 181 => 360
i_fActualPosition := 539 => 360
i_fActualPosition := 541 => 720
i_fActualPosition := 719 => 720
i_fActualPosition := 721 => 720
i_fActualPosition := -179 => 0
i_fActualPosition := -181 => -360
i_fActualPosition := -539 => -360
i_fActualPosition := -541 => -720
i_fActualPosition := -719 => -720
i_fActualPosition := -720 => -720
i_fActualPosition := -721 => -720

## Declaration

```st
(* Calculate the floor position of the current modulo turn.
This can be used to calculate the absolute floor position of a modulo servo axis
The calculation shifts the jitter around the completed modulo turn to half way the modulo turn, 
this to increase the acurrancy for calculating the number of complete moved modulo turns.
Return value is the closest complete modulo position (a multiple of i_fMod)
Formula:
F_fCalcCompleteModuloPosition := FLOOR((i_fActualPosition+(0.5*i_fMod))/i_fMod)*i_fMod

Example:
A 360 deg modulo axis:
A completed modulo turn is when the position is a multiple of 360.
F_fOffsetPos := FLOOR((i_fActualPosition+180)/360)*360

i_fActualPosition := 179 => 0
i_fActualPosition := 181 => 360
i_fActualPosition := 539 => 360
i_fActualPosition := 541 => 720
i_fActualPosition := 719 => 720
i_fActualPosition := 721 => 720

i_fActualPosition := -179 => 0
i_fActualPosition := -181 => -360
i_fActualPosition := -539 => -360
i_fActualPosition := -541 => -720
i_fActualPosition := -719 => -720
i_fActualPosition := -720 => -720
i_fActualPosition := -721 => -720
*)
 
FUNCTION F_fCalcFloorModuloPosition : LREAL
VAR_INPUT
	i_fActualPosition	: LREAL;
	i_fMod				: LREAL;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_fActualPosition` | `LREAL` | `` |  |
| `i_fMod` | `LREAL` | `` |  |
