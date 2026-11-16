
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Calc%20Motion%20Functions/F_fCalcFloorModuloPosition.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Calc%20Motion%20Functions/F_fCalcFloorModuloPosition.TcPOU)


# F_fCalcFloorModuloPosition (FUNCTION)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)

Calculate the floor position of the current modulo turn.<br>This can be used to calculate the absolute floor position of a modulo servo axis<br>The calculation shifts the jitter around the completed modulo turn to half way the modulo turn, <br>this to increase the acurrancy for calculating the number of complete moved modulo turns.<br>Return value is the closest complete modulo position (a multiple of i_fMod)<br>Formula:<br>F_fCalcCompleteModuloPosition := FLOOR((i_fActualPosition+(0.5*i_fMod))/i_fMod)*i_fMod<br>Example:<br>A 360 deg modulo axis:<br>A completed modulo turn is when the position is a multiple of 360.<br>F_fOffsetPos := FLOOR((i_fActualPosition+180)/360)*360<br>i_fActualPosition := 179 => 0<br>i_fActualPosition := 181 => 360<br>i_fActualPosition := 539 => 360<br>i_fActualPosition := 541 => 720<br>i_fActualPosition := 719 => 720<br>i_fActualPosition := 721 => 720<br>i_fActualPosition := -179 => 0<br>i_fActualPosition := -181 => -360<br>i_fActualPosition := -539 => -360<br>i_fActualPosition := -541 => -720<br>i_fActualPosition := -719 => -720<br>i_fActualPosition := -720 => -720<br>i_fActualPosition := -721 => -720

## Class Diagram
```mermaid
classDiagram
    class F_fCalcFloorModuloPosition {
        +i_fActualPosition : LREAL
        +i_fMod : LREAL
    }
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_fActualPosition` | `LREAL` |  | Actual position |
| `i_fMod` | `LREAL` |  | Modulo |












