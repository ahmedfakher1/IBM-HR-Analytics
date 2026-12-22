# IBM HR Analytics Dashboard

A Power BI report on why employees leave, built on the public IBM HR Analytics sample (a fictional dataset of 1,470 employees).

![Workforce overview](Dashboard%201.png)
![Attrition deep dive](Dashboard%202.png)

## Key figures

| Metric | Value |
| --- | --- |
| Employees | 1,470 |
| Employees who left | 237 |
| Attrition rate | 16.1% |
| Average age | 37 |
| Average years at the company | 7 |

## What the data says

* **Overtime triples the risk:** 30.5% of people working overtime left, against 10.4% of the others.
* **Sales representatives leave the most:** 33 of 83, almost 40%. Laboratory technicians lost more people (62) at a lower rate of 24%.
* **The youngest group is the most fragile:** 36% of employees aged 18 to 25 left.
* **R&D has the most leavers (133) and the lowest department rate,** 13.8%.
* **Leavers earned less:** $4,787 a month on average, against $6,833 for those who stayed.

## Reading the charts correctly

The charts show how many people left, not the rate. A large group can have the most leavers and still be the safest, which is why the rates above matter.

## Files

* `IBM HR Analytics.pbix`: the Power BI report
* `Dashboard 1.png`, `Dashboard 2.png`: report pages
* `IBM-HR-DATASET.csv`: employee records

## Tools

Power BI, Power Query, DAX
