# RetailPerformanceAnalysis
Retail Performance Analysis: As I continue on to the completion of my 3 out of 8 course certificates, for my Google Data Analytics Certificate, I decided to post my process of what I am learning and my projects. 
Today, I practiced using TRUE/FALSE logic and conditional formulas in Google Sheets to analyze retail employee performance.

Project Goal:
Identify top-performing employees, workers who may need training, and overtime patterns.

Key Analysis:
• Used comparison operators to evaluate sales thresholds
• Applied AND / OR logic to determine performance categories
• Built simple business rules using IF statements

Key Insights:
• Electronics employees generated the highest sales overall
• Two employees qualified as top performers based on high sales and low returns
• Several employees were working overtime, which could indicate staffing opportunities

This project helped me practice thinking like a data analyst — translating raw data into insights that support decision-making.

Here's what I actually practiced:
- How to turn the same formula in the spreadsheet 
Top Performer =AND(C2>100, D2<5) into SQL:
SELECT *
FROM sales_data
WHERE sales > 100
AND returns < 5 

Next step: applying this logic to larger datasets and SQL analysis.
