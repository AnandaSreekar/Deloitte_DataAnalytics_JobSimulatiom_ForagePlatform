# Deloitte Australia – Data Analytics Job Simulation (Forage)

Completed: December 25, 2026 | Status: Completed | Quiz: 10/10 (100%)

## Overview

Completed two practical tasks involving manufacturing telemetry analysis using Tableau and employee pay equality analysis using Microsoft Excel.

| Task | Tool | Outcome |
|---|---|---|
| 1 – Data Analysis | Tableau | Interactive factory and device downtime dashboard |
| 2 – Forensic Technology | Excel | Classification of employee pay equality scores |

```mermaid
flowchart TD
 A[Business data] --> B[Telemetry JSON]
 A --> C[Equality scores]
 B --> D[Tableau dashboard]
 C --> E[Excel classification]
 D --> F[Maintenance priorities]
 E --> G[Pay equality investigation priorities]
```

## Task 1 – Manufacturing Telemetry and Downtime Analysis

I analyzed manufacturing telemetry data using Tableau and developed an interactive dashboard to identify factories and device types with the highest potential downtime.

<details>
<summary>Detailed explanation – Telugu</summary>

Daikibo అనే manufacturing companyకి వివిధ ప్రదేశాల్లో నాలుగు factories ఉన్నాయి. ఈ factoriesలో manufacturing కోసం వివిధ రకాల machines ఉపయోగిస్తారు. ఆ machines ప్రతి 10 నిమిషాలకు ఒకసారి వాటి operating statusని telemetry data రూపంలో పంపిస్తాయి.

ఈ machinesలో ఏ factoryకి ఎక్కువ problems వస్తున్నాయి, ఏ రకమైన machinesకి ఎక్కువ maintenance అవసరం ఉందో గుర్తించడం మన task యొక్క ముఖ్య ఉద్దేశం.

**Step 1 – Data Import:** ముందుగా కంపెనీ ఇచ్చిన raw JSON telemetry dataని Tableauలో import చేసుకున్నాం.

**Step 2 – Calculated Field:** ఆ datasetలో ఉన్న Status field ఆధారంగా Unhealthy అనే కొత్త calculated fieldని create చేశాం. Machine status Healthy అయితే 0 minutes, Unhealthy అయితే 10 minutes వచ్చేలా formula రాశాం.

**Step 3 – Factory Analysis:** మొదటి sheetలో Factory names మరియు SUM(Unhealthy) ఉపయోగించి bar chart create చేశాం. దీని ద్వారా ఏ factoryలో మొత్తం potential downtime ఎక్కువగా ఉందో గుర్తించాం.

**Step 4 – Device Analysis:** రెండో sheetలో Device Type మరియు SUM(Unhealthy) ఉపయోగించి మరో bar chart create చేశాం. దీని ద్వారా ఏ రకమైన machinesకి ఎక్కువ downtime ఉందో గుర్తించాం.

**Step 5 – Dashboard Creation:** రెండు sheetsని ఒకే dashboardలో combine చేశాం. మొదటి chartకి Use as Filter అనే option enable చేశాం. దానివల్ల మొదటి chartలో ఏ factoryని select చేస్తే, రెండో chartలో ఆ factoryకి సంబంధించిన device types మరియు వాటి downtime మాత్రమే కనిపిస్తాయి.

**Step 6 – Final Analysis:** మొత్తం నాలుగు factoriesలో Daikibo Factory Seikoకి అత్యధిక potential downtime ఉందని గుర్తించాం. ఆ factoryని select చేసినప్పుడు Laser Welder అనే device type downtimeకి కారణమవుతున్నట్లు analysisలో కనిపించింది.

చివరగా interactive dashboard screenshot తీసుకొని Deloitte Forage platformలో submit చేశాం.

</details>

<details>
<summary>Detailed explanation – English</summary>

### Daikibo Telemetry Data Analysis Using Tableau

**Business Objective**

Daikibo is a manufacturing company that operates multiple factories across different geographical locations. These factories use various types of manufacturing machines that generate telemetry data every 10 minutes. The objective of this task was to analyze machine health data, identify the factory with the highest potential downtime, and determine which device types contribute to that downtime.

**Step 1 – Data Import**

I imported the raw JSON telemetry dataset provided by Daikibo into Tableau and selected all the required schema levels to access the factory, device, location, and machine status information.

**Step 2 – Creating a Calculated Field**

I created a calculated field called "Unhealthy" using the machine status field. Each unhealthy record was assigned 10 minutes of potential downtime, while healthy records were assigned zero minutes.

Formula:

```text
IF [Status] = "unhealthy" THEN 10 ELSE 0 END
```

This converted categorical machine status information into a numerical measure that could be aggregated and analyzed.

**Step 3 – Factory-Level Analysis**

I created a bar chart titled "Down Time per Factory" using the Factory dimension and SUM(Unhealthy) measure. This helped identify which factory experienced the highest total potential downtime.

**Step 4 – Device-Level Analysis**

I created another bar chart titled "Down Time per Device Type" using the Device Type dimension and SUM(Unhealthy) measure. This helped identify the device types contributing to machine downtime.

**Step 5 – Interactive Dashboard Creation**

I combined both worksheets into a single dashboard titled "Daikibo Telemetry Analysis." I enabled the "Use as Filter" option on the factory-level chart, allowing the device-level chart to update dynamically whenever a particular factory was selected.

**Step 6 – Findings and Submission**

The analysis identified Daikibo Factory Seiko as the factory with the highest potential downtime, with Laser Welder being the device type contributing to its downtime.

Finally, I selected the factory with the highest downtime, captured a screenshot of the interactive dashboard, and submitted it through the Deloitte Forage Virtual Job Simulation.

**Business Outcome**

The dashboard helps the company identify problematic factories and device types, prioritize machine maintenance, reduce potential production interruptions, and improve operational efficiency.

</details>

## Task 2 – Forensic Technology: Employee Pay Equality Analysis

I used Excel to classify equality scores and identify factory and job-role combinations with potential pay equality concerns.

<details>
<summary>Detailed explanation – Telugu</summary>

Daikibo కంపెనీలో employee compensationలో gender pay equality సమస్యలు ఉన్నాయా అని పరిశీలించడం ఈ task ఉద్దేశం. కంపెనీ ముందుగానే compensation dataని process చేసి Factory, Job Role, Equality Score అనే మూడు columns ఉన్న Excel file ఇచ్చింది. Equality Score -100 నుంచి +100 వరకు ఉంటుంది; 0 అంటే ideal equality.

**Step 1 – Data Review:** Excel file open చేసి మూడు columnsని పరిశీలించాను.

**Step 2 – New Column:** నాలుగో columnగా Equality Class create చేశాను.

**Step 3 – Classification:** ABS మరియు nested IF functions ఉపయోగించి score magnitude 10 వరకు Fair, 11 నుంచి 20 వరకు Unfair, 20 కంటే ఎక్కువైతే Highly Discriminative అని classify చేశాను.

**Step 4 – Formula Application:** D2లో formula పెట్టి D38 వరకు Ctrl + D ద్వారా apply చేశాను.

**Step 5 – Validation and Submission:** classificationsని check చేసి corrected Excel fileని Forageలో submit చేశాను.

**Business Outcome:** ఏ factory, job role combinationsలో pay equality concerns ఎక్కువగా ఉన్నాయో గుర్తించి further investigationకి priority ఇవ్వవచ్చు. Score ఒక్కటే discriminationకి తుది నిర్ధారణ కాదు.

</details>

<details>
<summary>Detailed explanation – English</summary>

**Business Objective:** Investigate potential gender pay inequality across Daikibo factories and job roles using preprocessed compensation equality scores.

**Step 1 – Data Review:** Opened the supplied Excel workbook containing Factory, Job Role and Equality Score. Scores ranged from -100 to +100, with zero representing ideal equality.

**Step 2 – New Column:** Created a fourth column named Equality Class.

**Step 3 – Classification:** Used ABS and nested IF functions to classify scores according to their magnitude.

```excel
=IF(ABS(C2)<=10,"Fair",IF(ABS(C2)<=20,"Unfair","Highly Discriminative"))
```

| Absolute score | Classification |
|---|---|
| 0–10 | Fair |
| 11–20 | Unfair |
| 21–100 | Highly Discriminative |

**Step 4 – Formula Application:** Applied the formula from D2 through D38 using Excel Fill Down (Ctrl + D).

**Step 5 – Validation and Submission:** Reviewed the classifications, corrected formula references and submitted the edited workbook through Forage.

**Business Outcome:** The classification helps prioritize factory and job-role combinations for further pay equality investigation. It is a screening indicator, not proof of discrimination.

</details>

## Skills Practiced

- Tableau: calculated fields, aggregation, bar charts, interactive dashboards and filtering
- Excel: ABS, nested IF, fill down and data validation checks
- Business analytics: interpreting telemetry and compensation indicators

## Completion

Completed both modules of the Deloitte Australia Data Analytics Job Simulation on Forage on December 25, 2026. Scored 100% (10/10) on the completion quiz and earned a completion certificate.

[View the simulation](https://www.theforage.com/simulations/deloitte-au/data-analytics-s5zy)

## Repository Note

This is an independent learning portfolio documenting a virtual job simulation, not employment or an internship with Deloitte. Simulation datasets and official model answers are not redistributed. Only share output files if the simulation's applicable terms permit public redistribution.
