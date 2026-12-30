# Does a forest beat last week’s rentals?

A bicycle operator needs a daily volume estimate for planning. Does a more complex model reduce absolute mistakes against a simple weekly reference?

## Reproduce

Use Python 3.12 and python -m pip install -r requirements.txt. Save [UCI Bike Sharing, Hadi Fanaee-T, CC BY 4.0](https://archive.ics.uci.edu/static/public/275/bike+sharing+dataset.zip) as input.zip in the working folder. Open dashboard.html locally alongside analysis.png. Lab.ipynb includes executed cells, a chart and interpretation.

Run from the project directory with assertions enabled.

`python study.py`

## Design

Use Hadi Fanaee-T’s UCI Bike Sharing day.csv. Sort 731 dates, verify consecutive days and confirm casual plus registered equals total. Remove seven leading observations with no weekly history. Use 634 earlier rows to fit a 120 tree forest with minimum leaf size five. Compare the final ninety days against counts seven days earlier. Each prediction assumes the preceding week is already observed.

Restrict features to weekly lag and calendar fields. Exclude same-day rider components because they reveal the target. Use signed forecast minus actual for bias and absolute differences for error.

## Evidence

The 724 usable observations have a median of 4,566 rentals. Earlier and current weekly counts correlate at 0.7566. Third quarter mean volume exceeds first quarter volume in this sample. From 3 October through 31 December 2012 the prior week has mean absolute error 1,450.46 versus 1,570.70 for the forest. Average overprediction falls from 409.70 to 158.40 with the forest. See results.txt for captured output.

## Limits and next step

Keep the weekly reference when absolute error is the priority. Compare rolling seasonal windows and forecasts available at decision time before changing staffing. One quarter cannot establish year-round performance.

[Reference](https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset)

![Analysis](analysis.png)