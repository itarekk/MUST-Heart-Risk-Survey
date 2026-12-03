# DAX Measures

All 18 measures in the report, copied from the Power BI model. The KPI card measures return HTML for the HTML Content visual.

## High Risk %

```dax
DIVIDE(CALCULATE(COUNTROWS(FILTER('DATA TEST','DATA TEST'[Heart_Risk_Level]="High"))), COUNTROWS('DATA TEST'))
```

## Total Respondents

```dax
COUNTROWS('DATA TEST')
```

## AVG Salt intake

```dax
AVERAGE('DATA TEST'[AVG_Daily_Salt_intake])
```

## Heart_Risk_Score_Measure

```dax
AVERAGEX(
    FILTER('DATA TEST', NOT(ISBLANK('DATA TEST'[Heart_Risk_Level]))),
    SWITCH(
        'DATA TEST'[Heart_Risk_Level],
        "Low", 1,
        "Medium", 2,
        "High", 3,
        BLANK()
    )
)
```

## AVG_Sleep

```dax
AVERAGE('DATA TEST'[Sleep hours])
```

## Average_Age

```dax
AVERAGE('DATA TEST'[Age])
```

## No_Exercise_Percentage

```dax
DIVIDE(
    CALCULATE(COUNTROWS(FILTER('DATA TEST', 'DATA TEST'[Do you exercise ?] = "No"))),
    COUNTROWS('DATA TEST')
)
```

## Family_Heart_History_Percentage

```dax
DIVIDE(
    CALCULATE(COUNTROWS(FILTER('DATA TEST', 'DATA TEST'[Family heart history ?] = "Yes"))),
    COUNTROWS('DATA TEST')
)
```

## Water_Intake_Category

```dax
VAR Water = SELECTEDVALUE('DATA TEST'[AVG_Daily_Water_intake])
RETURN
SWITCH(
    TRUE(),
    Water < 1, "< 1L",
    Water <= 1.5, "1 - 1.5L",
    Water <= 2.5, "1.5 - 2.5L",
    "> 2.5L"
)
```

## Heart Cases

```dax
COALESCE (
    CALCULATE ( COUNTROWS ( 'DATA TEST' ), 'DATA TEST'[Heart problems ?] = "Yes" ),
    0
)
```

## Self-reported heart problem

```dax
DIVIDE ( [Heart Cases], [Total Respondents] )
```

## HD % Family History

```dax
CALCULATE ( [Self-reported heart problem], 'DATA TEST'[Family heart history ?] = "Yes" )
```

## HD % Low Sleep

```dax
CALCULATE ( [Self-reported heart problem], 'DATA TEST'[Sleep hours] < 6 )
```

## HD % No Exercise

```dax
CALCULATE ( [Self-reported heart problem], 'DATA TEST'[Exercise_Flag] = "No" )
```

## KPI Card HTML

```dax
"<div style='background:#A42A3A;color:white;padding:16px;border-radius:12px;text-align:center;font-family:Segoe UI'>
<div style='font-size:32px;font-weight:bold'>" & FORMAT([Self-reported heart problem], "0.00%") & "</div>
<div style='font-size:13px'>Heart Disease % (self-reported)</div>
</div>"
```

## KPI Row 3 HTML

```dax
VAR card = "background:#A42A3A;color:white;padding:14px;border-radius:12px;text-align:center;flex:1;font-family:Segoe UI;"
RETURN
"<div style='display:flex;gap:10px'>
<div style='" & card & "'><div style='font-size:26px;font-weight:bold'>" & FORMAT([Self-reported heart problem], "0.00%") & "</div><div style='font-size:12px'>Self-reported heart problem %</div></div>
<div style='" & card & "'><div style='font-size:26px;font-weight:bold'>" & FORMAT([HD % Family History], "0.00%") & "</div><div style='font-size:12px'>Heart problem % (Family history)</div></div>
<div style='" & card & "'><div style='font-size:26px;font-weight:bold'>" & FORMAT([HD % Low Sleep], "0.00%") & "</div><div style='font-size:12px'>Heart problem % (Low sleep)</div></div>
<div style='" & card & "'><div style='font-size:26px;font-weight:bold'>" & FORMAT([HD % No Exercise], "0.00%") & "</div><div style='font-size:12px'>Heart problem % (No exercise)</div></div>
</div>"
```

## KPI Row HTML

```dax
VAR card = "background:#A42A3A;color:white;padding:14px;border-radius:12px;text-align:center;flex:1;font-family:Segoe UI;"
RETURN
"<div style='display:flex;gap:10px'>
<div style='" & card & "'><div style='font-size:26px;font-weight:bold'>" & FORMAT([Self-reported heart problem], "0.00%") & "</div><div style='font-size:12px'>Self-reported heart problem %</div></div>
<div style='" & card & "'><div style='font-size:26px;font-weight:bold'>" & FORMAT([Heart Cases], "0") & "</div><div style='font-size:12px'>Heart Cases</div></div>
<div style='" & card & "'><div style='font-size:26px;font-weight:bold'>" & FORMAT([Total Respondents], "0") & "</div><div style='font-size:12px'>Total Respondents</div></div>
<div style='" & card & "'><div style='font-size:26px;font-weight:bold'>" & FORMAT([High Risk %], "0.00%") & "</div><div style='font-size:12px'>High Risk %</div></div>
</div>"
```

## KPI Row 2 HTML

```dax
VAR card = "background:#A42A3A;color:white;padding:14px;border-radius:12px;text-align:center;flex:1;font-family:Segoe UI;"
RETURN
"<div style='display:flex;gap:10px'>
<div style='" & card & "'><div style='font-size:26px;font-weight:bold'>" & FORMAT([AVG_Sleep], "0.00") & "</div><div style='font-size:12px'>AVG Sleep hour</div></div>
<div style='" & card & "'><div style='font-size:26px;font-weight:bold'>" & FORMAT([Average_Age], "0.00") & "</div><div style='font-size:12px'>AVG Age</div></div>
<div style='" & card & "'><div style='font-size:26px;font-weight:bold'>" & FORMAT([No_Exercise_Percentage], "0.00%") & "</div><div style='font-size:12px'>No Exercise %</div></div>
<div style='" & card & "'><div style='font-size:26px;font-weight:bold'>" & FORMAT([Family_Heart_History_Percentage], "0.00%") & "</div><div style='font-size:12px'>Family heart history %</div></div>
</div>"
```
