Hospital Emergency Room Monthly Report Dashboard (Microsoft Excel)

An interactive executive dashboard built in Microsoft Excel to monitor Emergency Room (ER) patient volume, wait times, triage timeliness, satisfaction scores, and department referrals across monthly and annual reporting periods (2023–2024).

📌 Project Overview & Business Objective

Hospital Emergency Rooms face constant pressure to balance rapid patient throughput with high care quality. This project transforms raw ER patient encounter logs into an interactive self-service Excel dashboard that enables hospital administrators to:
• Track monthly patient arrivals, average wait times, and patient satisfaction scores
• Monitor admission conversion rates (Admitted vs. Not Admitted)
• Identify triage bottlenecks (On Time vs. Delay) and peak arrival days
• Analyze patient demographics (Age Group, Gender) and specialty department referral demand

🛠️ Excel Features & Architecture

• Pivot Tables & Pivot Charts: Engineered multi-dimensional Pivot Tables (Pivot Report tab) to aggregate distinct patient counts, average wait times, satisfaction scores, and percentage shares across time and clinical categories.
• Interactive Slicers: Connected Month (Jan–Dec) and Year (2023–2024) slicers across all Pivot Tables and charts for dynamic period-over-period filtering.
• KPI Sparkline Cards: Designed custom top-level KPI cards displaying headline metrics paired with daily trend area charts for rapid visual scanning.
• Conditional Data Bars: Applied in-cell data bars on the Admission Status summary table (% Status) to visually contrast admitted vs. discharged shares.
• Visualizations: Built Donut charts (Gender distribution), Pie charts (On-Time vs. Delay triage performance), Column charts (Age Group brackets), and Horizontal Bar charts (Department Referrals).

📊 Key Performance Indicators & Insights


1. Monthly Snapshot Comparison (Jan 2024 vs. Apr 2024)


Metric	January 2024	April 2024	Operational Takeaway
Total Patients (Distinct ID)
	513	469	~8.6% lower patient volume in April compared to January.
Average Wait Time
	36.32 mins	35.04 mins	Wait times improved slightly (-1.28 mins) as volume eased.
Avg Satisfaction Score
	4.96 / 10	4.63 / 10	Overall satisfaction remains below 5.0, signaling room for service-experience improvements.
Admission Rate
	52.4% Admitted (269) / 47.6% Not Admitted (244)	46.3% Admitted (217) / 53.7% Not Admitted (252)	January saw higher inpatient admission acuity, whereas April had more outpatient discharges.
Triage Timeliness
	38.4% On Time (197) / 61.6% Delay (316)	57.1% On Time (268) / 42.9% Delay (201)	Significant operational turnaround: On-time patient processing jumped by +18.7 percentage points in April.


2. Demographic & Clinical Referral Insights

• Specialty Referrals: The majority of ER visits require no external specialty referral (58.3% / 299 patients in Jan; 60.6% / 284 patients in Apr). Among referred cases, General Practice (103 in Jan; 92 in Apr) and Orthopedics (65 in Jan; 44 in Apr) account for the highest downstream demand.
• Broad Age Distribution: Patient volume is distributed evenly across all 10-year age brackets from pediatric (01–09) through geriatric (70–79), with ages 01–09 (76 patients) leading in January and ages 20–29 (69 patients) leading in April.
• Daily Volatility (January 2024): Daily arrivals ranged from 10 patients (Jan 19) to 25 patients (Jan 14), with average daily wait times peaking at 43.52 mins (Jan 8) and dipping as low as 27.73 mins (Jan 21).

💡 Operational Recommendations

1. Align Staffing with Surge Days: Deploy flexible triage and nursing shifts on high-volume days (such as mid-month surges where daily volume hits 21–25 patients) to keep wait times under the 30-minute benchmark.
2. Fast-Track Non-Referral Cases: Since ~60% of ER patients require no specialty referral, establish a dedicated rapid-care track for low-acuity visits to reduce overall ER congestion and lift satisfaction scores above 5.0.
3. Coordinate Downstream Capacity with General Practice & Orthopedics: Share monthly ER referral forecasts with General Practice and Orthopedics departments to streamline outpatient follow-up scheduling and reduce inpatient boarding delays.
