[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/GVLs/GVL_TwinCatChecks.TcGVL](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/GVLs/GVL_TwinCatChecks.TcGVL)


# GVL_TwinCatChecks (GVL)

## Class Diagram

```mermaid
classDiagram
    class GVL_TwinCatChecks {
        <<GVL Parameters>>
        UDINT CheckBounds_DINT_TooLow
        UDINT CheckBounds_DINT_TooHigh
        UDINT CheckDiv_DINT_DivBy0
        UDINT CheckDiv_LINT_DivBy0
        UDINT CheckDiv_LREAL_DivBy0
        UDINT CheckDiv_REAL_DivBy0
        UDINT CheckRange_LINT_TooLow
        UDINT CheckRange_LINT_TooHigh
        UDINT CheckRange_ULINT_TooLow
        UDINT CheckRange_ULINT_TooHigh
        UDINT CheckRange_DINT_TooLow
        UDINT CheckRange_DINT_TooHigh
        UDINT CheckRange_UDINT_TooLow
        UDINT CheckRange_UDINT_TooHigh
    }

    %% Styling
    classDef paramClass fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    class GVL_TwinCatChecks:::paramClass
```

## Variables

| Name | Type | Init | Description | Used By |
| ---- | ---- | ---- | ----------- | ------- |
| `CheckBounds_DINT_TooLow` |`UDINT`| `` | Counter: DINT bounds check too low. |-|
| `CheckBounds_DINT_TooHigh` |`UDINT`| `` | Counter: DINT bounds check too high. |-|
| `CheckDiv_DINT_DivBy0` |`UDINT`| `` | Counter: DINT division by zero. |-|
| `CheckDiv_LINT_DivBy0` |`UDINT`| `` | Counter: LINT division by zero. |-|
| `CheckDiv_LREAL_DivBy0` |`UDINT`| `` | Counter: LREAL division by zero. |-|
| `CheckDiv_REAL_DivBy0` |`UDINT`| `` | Counter: REAL division by zero. |-|
| `CheckRange_LINT_TooLow` |`UDINT`| `` | Counter: LINT range check too low. |-|
| `CheckRange_LINT_TooHigh` |`UDINT`| `` | Counter: LINT range check too high. |-|
| `CheckRange_ULINT_TooLow` |`UDINT`| `` | Counter: ULINT range check too low. |-|
| `CheckRange_ULINT_TooHigh` |`UDINT`| `` | Counter: ULINT range check too high. |-|
| `CheckRange_DINT_TooLow` |`UDINT`| `` | Counter: DINT range check too low. |-|
| `CheckRange_DINT_TooHigh` |`UDINT`| `` | Counter: DINT range check too high. |-|
| `CheckRange_UDINT_TooLow` |`UDINT`| `` | Counter: UDINT range check too low. |-|
| `CheckRange_UDINT_TooHigh` |`UDINT`| `` | Counter: UDINT range check too high. |-|

