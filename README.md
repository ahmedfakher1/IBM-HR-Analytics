# Employee Attrition & Workforce Analytics Dashboard

![Cover](cover.jpg)

**Attrition is 16%. That average hides a role where 4 in 10 people leave, and a habit that triples the risk.**

[See the full project on my portfolio](https://ahmedfakher-analytics.vercel.app/#/projects/employee-attrition-workforce)

| Employees | Employees who left | Attrition rate | Rate with overtime |
| --- | --- | --- | --- |
| **1,470** | **237** | **16%** | **30.5%** |

## Overview

A three-page HR report covering 1,470 employees: a landing page, a workforce overview, and a deep dive into who leaves by department, role, age, overtime, satisfaction and education.

**The problem:** A single attrition rate says that people leave. It does not say who, or where to act first. Spread evenly, a retention budget reaches many people who were never going to leave.

**The goal:** Move from one number to a short list of groups where retention effort would matter most.

## Dashboard

![Power BI HR dashboard showing employees by department, age group, gender, job role, job satisfaction and work-life balance](Dashboard%201.png)
*Workforce overview — headcount, department, age group, gender, role, satisfaction and work-life balance.*

![Power BI HR attrition dashboard with charts of attrition by department, overtime status, job role, age group, job satisfaction and education](Dashboard%202.png)
*Attrition deep dive — leavers by department, overtime, job role, age group, satisfaction and education.*

## What the data says

* **Overtime triples the risk.** 30.5% of people working overtime left, against 10.4% of those who did not. Leavers split roughly half and half, which looks harmless until you see that overtime workers are only 28% of staff.
* **Sales representatives leave the most.** 33 of 83 left, almost 40%. Laboratory technicians lost more people (62), but at a lower rate of 24%.
* **The youngest group is the most fragile.** 36% of employees aged 18 to 25 left. The 26 to 35 group lost the most people (116), at a rate of 19%.
* **R&D has the most leavers and the lowest rate.** 133 of the 237 came from Research & Development, yet its rate is 13.8%, below Sales at 20.6%.
* **Leavers earned less.** They averaged $4,787 a month against $6,833 for those who stayed.

## Recommendations

* Start with overtime: review workload and compensation in the teams that rely on it.
* Build a first-two-years program for sales representatives and employees under 26.
* Set targets by attrition rate as well as by number of leavers, so small teams at high risk are not missed.

## Good to know

These are patterns in a sample dataset. They show where to look first, not proof of why people leave.

## The data and how it was prepared

The public IBM HR Analytics sample, a fictional dataset made for practice: 1,470 employees with role, department, age, pay, overtime, satisfaction, tenure and whether they left.

* Prepared the employee data in Power Query: age bands, a check for duplicates and empty rows, and a 1 or 0 flag for people who left.
* Built DAX measures for headcount, active employees, employees who left, attrition rate and average age.
* Linked the pages with shared filters for department, role, gender, marital status, age and overtime.

## Files

* `IBM HR Analytics.pbix`: the Power BI report
* `IBM-HR-DATASET.csv`: employee records

## Tools

Power BI, Power Query, DAX
