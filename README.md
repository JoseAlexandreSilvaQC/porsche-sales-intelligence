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

4. AI-Assisted Development Process

4.1 Development Approach

The dashboard was developed with assistance from ChatGPT.

The development process followed an iterative approach:

1. Analyze the challenge requirements and dataset structure.
2. Define business questions and analytical objectives.
3. Prepare and validate the dataset using Python and Pandas.
4. Design the dashboard architecture and visual identity.
5. Generate the HTML, CSS, and JavaScript implementation.
6. Test filtering logic, calculations, charts, and table behavior.
7. Publish the final HTML application using GitHub Pages.

AI was used as a development assistant, not as a substitute for data validation or technical decision-making.

4.2 Initial Development Prompt

The initial development instructions established the following requirements:

- Create a single-file HTML sales dashboard.
- Use the sanitized Porsche sales dataset.
- Adopt a premium visual identity inspired by Porsche.
- Combine executive indicators with analytical exploration.
- Include interactive and combinable filters.
- Use Chart.js for data visualization.
- Include a detailed sales records table.
- Preserve all 100 records.
- Avoid exposing personally identifying information.
- Distinguish recorded sales value from delivered sales value.
- Handle invalid dates without inventing corrections.
- Ensure the application works as a standalone HTML file.

4.3 Iterative Refinement

The initial implementation was refined through several development stages.

Stage 1: Data Engine

A JavaScript filtering and calculation engine was developed and tested independently.

It included:

- Multiple-value filtering.
- Combined filters.
- Date-range filtering.
- Dynamic filter options.
- Executive KPI calculations.
- Handling of records with invalid dates.

The independent filter engine passed eight validation tests.

Stage 2: Dashboard Implementation

The dashboard was generated as a single HTML file, with embedded sales data and JavaScript logic.

The interface included:

- Six interactive categorical filters.
- Two date-range controls.
- Four executive indicators.
- Four analytical charts.
- A detailed sales table with pagination.

Stage 3: Functional Validation

The published application was manually tested.

The tests confirmed that:

- The dashboard loads in the browser.
- Filters update the displayed information.
- Multiple filters work together.
- Charts respond to filter changes.
- The table reflects the selected filters.
- The application works on a mobile device.

4.4 Technical Decisions

Several decisions were made to preserve data integrity:

- Invalid dates were not automatically corrected.
- Cancelled records were preserved.
- Currency was not assumed because the dataset did not establish a reliable currency unit.
- Recorded value was kept separate from delivered value.
- Personally identifying fields were excluded from the public dataset.

These decisions were made to avoid misleading business interpretations.

4.5 AI Usage and Human Validation

ChatGPT assisted with architecture, code generation, debugging, data analysis, and documentation.

The developer reviewed the dataset, validated numerical results, executed independent tests, and manually checked the published dashboard.

The final implementation was therefore developed through an iterative human-guided process rather than accepting AI-generated output without verification.

5. Architecture and Technologies

5.1 Application Architecture

PORSCHE | SALES INTELLIGENCE uses a lightweight client-side architecture.

The application is delivered as a single HTML file containing the interface, styles, JavaScript logic, and embedded sales dataset.

The browser performs filtering, KPI calculations, chart updates, and table rendering without requiring a dedicated backend or database.

Architecture flow:

Sanitized Excel Dataset
          |
          v
Python + Pandas
          |
          v
Data Validation and Transformation
          |
          v
JSON Export and Validation
          |
          v
Single HTML Application
          |
          +---- HTML: Structure
          |
          +---- CSS: Visual Design
          |
          +---- JavaScript: Filtering and Calculations
          |
          +---- Embedded JSON: Sales Records
          |
          +---- Chart.js: Data Visualization
          |
          v
Browser
          |
          v
GitHub Pages

5.2 Technology Stack

Technology| Role
Python| Data preparation and validation
Pandas| Data transformation and analysis
JSON| Structured data exchange and embedding
HTML5| Dashboard structure
CSS3| Layout, styling, and responsiveness
JavaScript| Filtering, calculations, and interactions
Chart.js| Interactive charts
Google Colab| Cloud-based development environment
GitHub| Source code repository
GitHub Pages| Public application hosting

5.3 Dashboard Components

The application contains the following components:

Executive Indicators

- Filtered record count.
- Total recorded value.
- Delivered value.
- Cancelled record count.

Interactive Filters

- Porsche model.
- Model year.
- State.
- City.
- Payment method.
- Delivery status.
- Start date.
- End date.

Analytical Visualizations

- Top 10 models by recorded value.
- Delivery status distribution.
- Monthly recorded value.
- Payment method distribution.

Sales Data Explorer

- Detailed sales records.
- Pagination.
- Filter-dependent table updates.
- Display of invalid dates.

5.4 Filtering and Calculation Logic

Filters operate cumulatively.

When a selection changes, the dashboard updates its indicators, charts, and table using the filtered dataset.

The application also supports dependent city options based on selected states.

Date-range filtering excludes records without valid sale dates because those records cannot be reliably assigned to a time interval.

5.5 Deployment Architecture

The application is hosted through GitHub Pages.

The repository contains the HTML application, which is served directly to visitors through a public web address.

No server-side application or database connection is required.

Chart.js is loaded through a CDN, so an internet connection is required for the chart library to load correctly.

5.6 Design Principles

The visual design follows a premium automotive aesthetic inspired by Porsche.

The interface uses:

- Dark graphite and obsidian backgrounds.
- Red accent elements.
- White and titanium-grey typography.
- A structured executive layout.
- Responsive components for smaller screens.

The design aims to balance visual identity, readability, and analytical functionality.

6. Deployment and Project Evidence

6.1 Public Repository

The source code is available in a public GitHub repository:

Repository:
https://github.com/josealexandresilvaqc/porsche-sales-intelligence

6.2 Live Dashboard

The dashboard is publicly accessible through GitHub Pages:

Live Application:
https://josealexandresilvaqc.github.io/porsche-sales-intelligence/

6.3 Deployment Process

The deployment followed these steps:

1. Generated the final HTML application using Google Colab.
2. Downloaded the "index.html" file.
3. Created a public GitHub repository.
4. Uploaded the HTML file to the repository root.
5. Enabled GitHub Pages using the "main" branch and root directory.
6. Accessed the published application through its public URL.
7. Tested the dashboard in a mobile browser.

6.4 Functional Evidence

The published application was manually tested for the following behaviors:

Test| Observed result
Dashboard loading| Successful
KPI rendering| Successful
Chart rendering| Successful
Individual filters| Successful
Combined filters| Successful
Chart updates after filtering| Successful
Table updates after filtering| Successful
Mobile browser access| Successful

These results represent manual functional validation, not a complete automated cross-browser or accessibility audit.

6.5 Screenshots

Screenshots of the published application should be added here to document its appearance and behavior.

Recommended evidence:

1. Full dashboard overview.
2. Dashboard with a Porsche model filter applied.
3. Dashboard with combined filters applied.
4. Filtered sales table.

Suggested repository structure:

porsche-sales-intelligence/
│
├── index.html
├── README.md
│
└── screenshots/
    ├── dashboard-overview.png
    ├── model-filter.png
    ├── combined-filters.png
    └── filtered-table.png

The screenshots are documentation evidence and should be added after capturing the actual published application.

7. Limitations and Future Improvements

7.1 Current Limitations

The current implementation has some limitations:

- The application operates entirely on the client side.
- Sales records are embedded directly in the HTML file.
- Chart.js depends on an external CDN and internet connectivity.
- The dataset contains 24 invalid dates that cannot be reliably used in temporal analysis.
- The dashboard represents only the supplied 100-record dataset and does not receive automatic updates.
- The application does not provide authentication or role-based access control.

7.2 Future Improvements

Potential future improvements include:

- Automated data ingestion and refresh.
- Additional geographical analysis.
- More advanced sales performance indicators.
- Automated data quality monitoring.
- Expanded testing across browsers and devices.
- Accessibility improvements.
- Backend integration for larger datasets.

These improvements are possibilities for future versions and are not presented as existing features.

8. Conclusion

PORSCHE | SALES INTELLIGENCE demonstrates an end-to-end process of transforming a sanitized sales dataset into an interactive business intelligence application.

The project combines data preparation, validation, analytical reasoning, AI-assisted development, frontend implementation, and public deployment.

Its main contribution is not simply the creation of charts, but the process of defining business questions, preserving data integrity, validating calculations, and presenting information through an interactive interface.

The project also demonstrates the importance of reviewing AI-generated solutions instead of accepting generated code without testing.

Project Status: Published and manually functionally tested.

Live Dashboard:
https://josealexandresilvaqc.github.io/porsche-sales-intelligence/

Source Repository:
https://github.com/josealexandresilvaqc/porsche-sales-intelligence/

---

Author

José Alexandre da Silva

Developed as part of the DIO challenge: Criando uma Dashboard da Porsche com Agentes de IA.
