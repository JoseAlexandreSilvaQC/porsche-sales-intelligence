PORSCHE | SALES INTELLIGENCE

Interactive Sales Dashboard | Data Analytics | Business Intelligence

""Live Dashboard" (https://img.shields.io/badge/Live-Dashboard-red)" (https://josealexandresilvaqc.github.io/porsche-sales-intelligence/)
""HTML" (https://img.shields.io/badge/HTML5-Document-orange)" (https://developer.mozilla.org/en-US/docs/Web/HTML)
""JavaScript" (https://img.shields.io/badge/JavaScript-Interactive-yellow)" (https://developer.mozilla.org/en-US/docs/Web/JavaScript)
""Chart.js" (https://img.shields.io/badge/Charts-Chart.js-ff6384)" (https://www.chartjs.org/)

1. Project Overview

PORSCHE | SALES INTELLIGENCE is an interactive sales analytics dashboard developed to transform a sanitized dataset containing 100 Porsche sales records into structured business insights.

The project focuses on data exploration, business intelligence, interactive visualization, and decision support.

The dashboard was developed as a single-file HTML application, combining HTML, CSS, JavaScript, and Chart.js. It provides interactive filters, executive indicators, analytical charts, and a detailed sales table.

The application is publicly available through GitHub Pages.

Project Objective

The main objective is to demonstrate how structured data preparation and carefully selected business questions can transform raw sales records into useful analytical information.

Rather than presenting charts without context, the dashboard is organized around specific business questions.

2. Business Questions

The dashboard was designed around three main business questions.

Question 1: Which Porsche models concentrate the highest recorded sales value?

Business purpose: Identify the models with the highest financial representation in the dataset.

Visualization: Top 10 Porsche models by recorded value.

Analytical value: Helps explore the distribution of recorded sales value across different vehicle models.

Question 2: How are sales records distributed across delivery statuses?

Business purpose: Understand the operational distribution of sales according to their delivery status.

Visualization: Delivery status distribution and executive indicators.

Analytical value: Helps identify delivered, pending, in-transit, and cancelled records.

Question 3: How does recorded sales value evolve over time and across payment methods?

Business purpose: Explore temporal patterns and the distribution of recorded sales value across payment categories.

Visualizations: Monthly recorded sales value and payment method distribution.

Analytical value: Supports the exploration of sales patterns and payment preferences represented in the dataset.

---

Important: Recorded sales value is not automatically equivalent to realized revenue or net revenue. The dashboard preserves this distinction and does not assume that every recorded transaction was completed.

3. Data Preparation and Quality

3.1 Source Dataset

The project uses a sanitized Porsche sales dataset containing 100 sales records.

The original spreadsheet contained 21 columns, including raw and sanitized versions of the data. For the dashboard, a reduced analytical dataset was created using 10 fields:

Field| Description
sale_id| Unique sales record identifier
sale_date| Sale date
model| Porsche vehicle model
model_year| Vehicle model year
sales_price| Recorded sales price
mileage| Vehicle mileage
payment_method| Payment method
city| City associated with the record
state| State associated with the record
delivery_status| Current delivery status

Only the selected analytical fields were included in the published dashboard. Personally identifying customer and salesperson fields were excluded.

3.2 Data Transformation

The dataset was processed using Python and Pandas.

The preparation process included:

- Selection of sanitized columns.
- Renaming columns to consistent analytical field names.
- Conversion of sale dates into datetime values.
- Conversion of model years into numeric values.
- Conversion of sales prices into numeric values.
- Conversion and validation of mileage values.
- Standardization of the dataset structure for analytical processing.
- Export and validation of the transformed data in JSON format.

3.3 Data Quality Assessment

The following validation results were obtained:

Validation| Result
Total records| 100
Selected fields| 10
Duplicate sale IDs| 0
Missing values in the original dataset| 0
Valid sale dates| 76
Invalid sale dates| 24
Non-numeric sales prices| 0
Negative mileage values| 0

3.4 Handling Invalid Dates

During date conversion, 24 records were identified with invalid date values.

Examples included dates such as:

- "2024-02-30"
- "April 31st, 2024"

These values could not be interpreted as valid calendar dates.

Instead of inventing corrections, the affected dates were converted to null values.

The original sales records were preserved.

Records with invalid dates remain available in non-temporal analyses, including financial indicators and categorical distributions. They are excluded from temporal analysis when a valid date is required, such as monthly sales visualization or date-range filtering.

3.5 Financial Data Integrity

The financial values were validated after numeric conversion.

Metric| Validated result
Total recorded value| 12,827,800.50
Minimum recorded value| 58,900.00
Maximum recorded value| 286,500.00

The dashboard uses currency-neutral formatting because the dataset does not establish a sufficiently reliable currency unit.

Recorded sales value must not be interpreted automatically as realized or net revenue.

3.6 Data Preservation

All 100 records were retained, including the seven records classified as Cancelled.

No records were removed merely because their delivery status was not Delivered or because their sale date was invalid.

This approach preserves the distinction between data quality issues and business transaction status.
