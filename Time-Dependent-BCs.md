Переменные от времени граничные условия можно задать несколькими способами:
1) **Сonstant value**
```C++
uniformValue    constant 1.0;
```

2) **inline table**
```C++
uniformValue     table
(
    (  0   0.0)
    (100  10.0)
);
```

3) **OpenFOAM table file**
```C++
uniformValue     tableFile;
tableFileCoeffs
{
    fileName     "$FOAM_CASE/myDataFile"
    outOfBounds  clamp;
}
```

4) **CSV file**
```C++
uniformValue     csvFile;
csvFileCoeffs
{
    fileName         "$FOAM_CASE/myDataFile"
    outOfBounds      clamp;
    hasHeaderLine    true;
    refColumn        0;
    componentColumns (0 1 2); // vector example
}
```

5) **polynomial**
```C++
uniformValue     polynomial // y = 0.1 + 1.3x^2 + 2.7x^3
(
    (0.1     0)
    (1.3   2.0)
    (2.7   3.0)
);
```

The BCs that include time-varying options in v2.1.0 are:

- `flowRateInletVelocity`: inlet condition with time-varying flow-rate.
- `oscillatingFixedValue`: oscillatory fixed value condition with time-varying amplitude and frequency.
- `rotatingPressureInletOutletVelocity```: total pressure condition for a rotating patch with time-varying angular velocity.
- `rotatingTotalPressure`: total pressure condition for a rotating patch with time-varying angular velocity.
- `rotatingWallVelocity`: velocity condition for a rotating boundary, e.g. a wheel, with time-varying angular velocity.
- `uniformFixedValue`: general fixed value condition with time-varying value.
- `uniformTotalPressure`: total pressure condition with time-varying pressure.