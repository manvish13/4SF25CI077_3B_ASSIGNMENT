---
## Conclusion

This workflow transformed the raw `flight_price.xlsx` dataset (`10,683 × 11`, predominantly raw text strings) into a fully validated, analysis- and model-ready numerical dataset (`10,462 × 42`, saved to `flight_price_cleaned_engineered.csv`).

### Summary of Key Decisions & Findings
* **Data Quality & Cleaning:** Removed **220 exact duplicate rows** (preventing scrape bias and potential ML leakage), merged the synonym destination **`New Delhi` → `Delhi`** (both mapping to `DEL`, with March seasonality cleanly separated into `Journey_Month`), standardized **`No Info` → `No info`**, imputed the single missing `Total_Stops` entry with **`1 stop`** (corroborated by both global mode and identical flight schedules), removed **1 physically impossible `5m` 2-stop flight**, and retained legitimate business-class and peak-fare high-price outliers.
* **Key Pricing Drivers (EDA):** Ticket prices are right-skewed (mean **₹9,027**, median **₹8,266**) and strongly shaped by **number of stops** ($r = +0.60$), **flight duration** ($r = +0.50$), **airline tier** (premium full-service and Business class vs. low-cost carriers), **origin–destination corridor**, and **month/day seasonality** (March peak vs. April dip).
* **Feature Engineering & Encoding:** Extracted validated integer features for journey date (`Journey_Day`, `Journey_Month`, `Journey_Year`), departure/arrival timings (`Dep_Hour`, `Dep_Minute`, `Arrival_Hour`, `Arrival_Minute`, `Is_Overnight_Arrival`), ordinal `Total_Stops`, and total `Duration_Minutes`; dropped redundant/high-cardinality raw text fields (`Date_of_Journey`, `Dep_Time`, `Arrival_Time`, `Duration`, `Route`); and applied One-Hot Encoding to `Airline`, `Source`, `Destination`, and `Additional_Info` with **zero missing values, zero remaining string columns, and zero unexpected row changes**.
```[span_0](start_span)[span_0](end_span)
