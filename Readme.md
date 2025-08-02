## Project: End-to-End Supply Chain Analytics using AI Tools

This project demonstrates how to build an end-to-end analytics solution in the supply chain domain using modern AI tools like **N8N** and **Quadratic**, integrating with a **PostgreSQL** database. It's designed to teach important supply chain concepts and project building with an AI tool mindset, making it a valuable addition to a resume or project portfolio.

### 1. Problem Statement & Business Context

Atlake Mart, a Gujarat-based organic food manufacturer that has expanded to New Jersey, is facing challenges with **customer dissatisfaction regarding order management due to an immature supply chain**. Bruce Hurali, the COO, wants to fix this before scaling, as they are not able to maintain optimum inventory. Tony Sharma, Head of Analytics, assigned Peter Pande to find an AI-powered solution to create quick insights. Peter identified **Quadratic** (an AI-powered spreadsheet with database connection) and **N8N** (for data migration automation) to solve this classic supply chain issue.

### 2. Technical Architecture & Data Flow

The project's technical architecture involves a seamless flow of data:
1.  **Data Source**: Raw sales data for India and USA (aggregate and order line items) are received via **email as CSV files**. These files are provided to users to replicate the workflow by sending them to their own email inbox.

2.  **Automation & Ingestion (N8N)**: **N8N** is an **AI agentic workflow automation tool** that monitors a designated email inbox for specific subjects (e.g., "daily sales"). It then **extracts data from attached CSV files and converts it into JSON format**.

3.  **Database (PostgreSQL on Supabase)**: The processed data is **ingested into a PostgreSQL database**, hosted on **Supabase.com**.  The database includes two fact tables (`fact_orders_aggregate`, `fact_order_line_items`) and three dimension tables (`dim_customers`, `dim_products`, `dim_target_orders`).
4.  **AI-Powered Analysis (Quadratic)**: **Quadratic**, an AI-powered spreadsheet, connects to the PostgreSQL database to **pull the ingested data**. Users can then perform **prompt-based AI analysis** within Quadratic.

### 3. Key Project Steps & Features

The project involves several crucial steps performed using N8N and Quadratic:

#### 3.1 N8N Setup & Data Ingestion
*   **N8N Configuration**: Sign in to n8.io and create a workflow.
*   **Gmail Integration**: Configure the first step to "monitor Gmail on message received". Authenticate with your Google account and set up filters (e.g., label: `inbox`, subject: `daily sales`) to access attachments.
*   **Data Extraction**: Add a step to "extract from file" (CSV) for both aggregate and order line item files, converting data to JSON format.
*   **PostgreSQL Insertion**: Connect N8N to your Supabase PostgreSQL database by providing host, port, database name, user, and password. **Map extracted fields to corresponding table columns** (e.g., `fact_orders_aggregate`, `fact_order_line_items`).
    *   **Date Formatting**: Crucially, **date fields (e.g., `order_placement_date`) require conversion** using `toDateTime` and specifying the input format (`ddMMMyy`) before formatting to an ISO standard (`YYYY-MM-DD`) for smoother ingestion into PostgreSQL.
*   **Workflow Execution**: Manually trigger or activate the N8N workflow to ingest data, ensuring both India and USA sales data for relevant dates are updated in the PostgreSQL tables.

#### 3.2 Quadratic for Data Analysis

*   **Quadratic Connection**: Access quadratichq.com, open a new file, and connect to your PostgreSQL database using the same Supabase credentials.
*   **Data Pull**: Pull data from all fact and dimension tables into separate sheets in Quadratic. **Ensure queries run without `LIMIT` clauses** to fetch all records from larger tables.
*   **AI-Powered Data Preparation**:
    *   **Create Date Table**: Use an AI prompt (e.g., "create a date table that has dates from March 1st to March 31st") to generate a `dim_date` table with year, month, and day columns. Quadratic uses AI to write and execute Python code for this.
    *   **Generate Exchange Rates**: Create an `exchange_rates` sheet and use a prompt with your **OpenExchangeRates API key** (`app_id`) to generate a USD to INR exchange rate table for a specified date range. This is essential for cross-country sales analysis.
    *   **Data Cleaning & Summarization**: In a `fact_summary` sheet, use a comprehensive prompt to **load, clean, and merge data** from fact, dimension, and exchange rate tables. This includes converting data types (e.g., product/customer IDs to numeric, dates to datetime), removing whitespace, handling nulls, and calculating total amounts with currency conversion.

#### 3.3 Supply Chain KPIs and Business Questions

The project focuses on calculating and analyzing key supply chain performance indicators (KPIs) and answering business questions using Quadratic's AI capabilities.

*   **Key Supply Chain KPIs**:
    *   **Total Orders**: Total number of distinct orders placed.
    *   **Total Order Lines**: Total number of individual items within all orders.
    *   **Line Fill Rate Percentage**: Ratio of successfully delivered lines to total ordered lines (e.g., 2/3 for 2 out of 3 lines delivered in full).
    *   **Volume Fill Rate Percentage**: Ratio of total quantity delivered to total quantity ordered (e.g., 17/20 or 85% for total quantities). Important for sales and supply managers.
    *   **On-Time Orders**: Number of orders delivered by or before the agreed delivery date (calculated at order level). Used by warehouse and distribution teams.
    *   **In-Full Percentage**: Number of orders delivered with all ordered items in full quantity (calculated at order level, very harsh metric). Used by supply managers.
    *   **On-Time In-Full (OTIF) Percentage**: The most important metric, also called **Reliability**. It's the percentage of orders delivered both on time and in full. This is a critical metric for supply chain directors/VPs and influences customer retention, service level agreements, and contracts.
*   **AI for KPI Calculation**: Quadratic can calculate these KPIs by simply pasting a prompt with their names, and it will generate the necessary Python code based on its understanding of the metrics and your data.
*   **Answering Business Questions**: Ask direct business questions in plain language (e.g., "Show me monthly on-time performance by cities," "Show me the top five customers based on their order value and their on-time in full percentage"). Quadratic can generate charts or tables in response.