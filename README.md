# auto-claims-severity-analysis
Auto Insurance Claims Severity Analysis

Analysis of the drivers of auto insurance claim severity, using SQL and Python on a 1,000-record claims dataset.

Business Question

Which factors drive higher average claim costs, and where should an insurer focus its pricing and claims attention?

Dataset: https://www.kaggle.com/datasets/antopravinjohnbosco/auto-insurance-claims-fraud-detection
Source: Size: 1,000 records, 39 fields
Key fields: total_claim_amount (target), injury_claim, property_claim, vehicle_claim, incident_type, collision_type, incident_severity, auto_make, fraud_reported
Note: This is a public sample dataset. Results illustrate the method and may not reflect real market conditions.
Tools
SQL for aggregation and segment comparisons
Python (pandas, seaborn) for cleaning and charts
Power BI [optional, if used]
Method
Integrity check. Confirmed that injury_claim + property_claim + vehicle_claim equals total_claim_amount for all 1,000 records.
Missing values. 178 records had collision_type recorded as "?". Rather than imputing the mode (which would have inflated "Rear Collision" from 292 to 470), these were grouped as "Unknown." All 178 are parked-car or vehicle-theft incidents, which have no collision, so the label is accurate.
Field reliability check. The property_damage flag did not match recorded property claim amounts. Over 95% of "NO" records had a property claim above zero, so the field was excluded from segmentation.
Analysis. Compared average claim amounts by incident type, incident severity, and automobile make. For makes, checked collision share to see whether incident mix explained the differences.
Key Findings
Collisions drive nearly all claim severity. Single-vehicle collisions average $64,445 and multi-vehicle collisions average $61,637. Parked-car ($5,308) and vehicle-theft ($5,517) claims are about one-twelfth of that size.
Vehicle damage is the largest part of collision claims. For both collision types, vehicle claims make up about 70% of the total.
Incident severity labels explain little within collisions. Major Damage, Minor Damage, and Total Loss averages fall within about $5,000 of each other. Total Loss averages are slightly below Major Damage, which is counterintuitive and suggests the severity label is a weak signal in this dataset.
Average claim varies by make, with a caveat. Averages range from about $46,500 (Toyota) to about $56,600 (Ford). Toyota has a lower collision share (74%) than most makes (78% to 86%), which accounts for part of its lower average. Among the other makes, collision share is similar, so the remaining differences are not explained by incident mix alone. Vehicle age or model year may contribute and was not tested here.
Charts
chart_1_avg_claim_by_incident_type.png: Average total claim by incident type (four categories, values labeled)
chart_2_avg_claim_by_incident_and_severity.png: Average claim by incident type and severity
chart_3_avg_claim_by_make.png: Average total claim by automobile make
Limitations
Synthetic or sample data. Patterns may be stronger or weaker than in real claims.
Uneven incident mix. Collisions make up about 91% of claims, so findings about collision severity are better supported than findings about theft or parked-car incidents.
Unreliable source flag. The property_damage field does not align with property claim amounts and was not used.
Correlation, not causation. The analysis shows differences in averages. It does not explain why they exist. For example, the make differences could reflect vehicle age, repair costs, or other factors not in the data.
Small cells in some comparisons. Severity-by-incident-type cells have varying sample sizes. Check counts before relying on individual averages.
Future Work
Test whether vehicle age or auto_year explains the make differences.
Model total_claim_amount with regression, using incident type, make, and customer profile.
Add the fraud analysis (fraud_reported rates by segment) as a separate section.
Repository Structure
├── data/              # Source CSV (or link to source)
├── sql/               # Starter queries and analysis queries
├── notebooks/         # Python cleaning and charts
├── charts/            # Exported PNG files
└── README.md
Author

Sumita Trivedi | www.linkedin.com/in/sumita-trivedi-3942b744
