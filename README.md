# E-Commerce-Business-Analytics-Dashboard
## 1. Project Title / Headline
EComPulse: Multi-Channel E-Commerce Business Performance Dashboard A dynamic, interactive corporate intelligence tool built to track end-to-end retail and online business metrics—focusing on monthly sales velocities, channel performance profiling, demographic demand matrix, and regional order fulfillment distributions.

## 2. Short Description / Purpose
The EComPulse Dashboard is a visually engaging and deeply analytical Power BI reporting workspace designed to help retail managers, digital marketers, and operational executives evaluate commercial performance. By consolidating raw transaction sheets into structured metrics, this dashboard breaks down total gross sales across top third-party platform channels, exposes behavioral trends across distinct gender and age groups, and tracks logistics order fulfillment states. This tool is intended for use by strategic business analysts and operational planners who want to move away from rigid ledger matrices and transition into data-driven e-commerce market development.

## 3. Tech Stack
The dashboard architecture is engineered using the following core business intelligence tools and technologies:

=> Power BI Desktop – The main authoring environment used for dashboard visualization, corporate standard UI/UX design, and canvas layout development.

=> Power Query – The structural data transformation layer utilized to parse order timelines, filter system anomalies, and cleanse geographic indicators across multi-sheet sources.

=> DAX (Data Analysis Expressions) – Used for calculating foundational indicators (such as Total Sales, Total Quantities, Sales Per Order Value, and percentage channel allocations).

=> Data Modeling – Optimized Star Schema model connecting the core transaction journal table (Dataset) with specialized categorical views (including channel metrics like Channel Wise Sales, localized tracking like Sales Performance - Top 5 City, and temporal scales) to establish flawless cross-filtering.

=> File Format – .pbix for active workspace configuration alongside .xlsx/.csv format assets representing the dataset foundation.

## 4. Data Source
=> Source: Internal Enterprise Resource Planning (ERP) Transaction Logs & Consolidated Online Marketplace Channels.

=> Structure: The metrics are extracted from a corporate marketplace log containing over 31,000 unique records. The underlying schemas map distinct data categories: Order IDs, Customer demographics (Age, Gender, Age Groups like Teenager, Adult, Senior), Temporal sequences (Dates, Months), Fulfillment States (Delivered, Cancelled, Refunded, Returned), Platform Channels (Pickaboo, PriyoShop, AjkerDeal, Daraz, Chaldal), and regional vectors (Districts, Divisions).

## 5. Features / Highlights
## STEP 1 - Start with the Business Problem
The commercial sales and supply chain leadership faced persistent coordination blindspots regarding channel profitability and fulfillment velocity. Because marketplace data flows from disparate platforms without centralized processing, the management team could not easily track why certain quarters suffered sudden delivery return trends, which consumer demographics drove baseline profit margins, or which localized regions contributed to the bulk of transactional amounts. Without dynamic metrics, the operation risked overspending on marketing channels that failed to generate solid conversion volumes.

## STEP 2 - Define the Goal of the Dashboard
The goal of this dashboard was to deploy an end-to-end "Commercial Single Source of Truth" that monitors total sales volumes, tracks delivery pipeline bottlenecks, and evaluates customer demographics. It focuses on isolating top-performing operational channels, validating buyer distributions, monitoring order outcomes (Delivered vs. Cancelled/Returned), and profiling regional financial performance (such as top cities in Chittagong, Dhaka, and Khulna divisions) to scale marketing and logistics workflows.

## STEP 3 - Walk Through the Key Visuals
=> Strategic Financial KPI Cards: Positioned prominently at the very top of the interface to give decision-makers instant access to absolute performance baselines: Total Sales (21,176,377 BDT), Total Orders (31,047 Placed), Total Quantity Sold (31,237 Items), and Average Sales Per Order (682 BDT).

=> Temporal Sales vs. Orders Velocity Grid: A continuous trend visual tracking financial fluctuations across months—showing clear performance variations starting from peak periods like January (1.82M Sales / 2,702 Orders) and March (1.92M Sales / 2,819 Orders) through late-year baselines in November and December.

=> Demographic Value & Age Matrix: A composite gender contribution visual showing that female buyers drive the primary share of total revenue (13,562,773 BDT / ~64%) compared to male consumers (7,613,604 BDT / ~36%), paired with a matrix splitting purchase behavior across age groups (Adult, Teenager, Senior).

=> Multi-Channel Performance Ladder: A clear horizontal ranking chart detailing revenue contributions from active digital channels, proving that Pickaboo (7.51M BDT) and PriyoShop (4.94M BDT) represent the highest sales drivers, followed tightly by AjkerDeal (4.57M BDT), with Daraz and Chaldal finishing the baseline tracking.

=> Regional Performance & Order Status Visuals: Structured geo-bars displaying revenue across high-performing localized nodes (such as Chittagong leading with 729K BDT, alongside Patuakhali and Brahmanbaria) backed up by fulfillment summaries tracking absolute delivery volumes (28,641 Delivered Orders vs. operational loss parameters like 1,045 Returns and 844 Cancellations).

## STEP 4 - Highlight the Insight
By cross-filtering the Multi-Channel Performance Ladder against the Demographic Matrix, a critical commercial trend was uncovered: while the female adult customer segment generated the largest volume of online transactions, their purchases were heavily concentrated through specific channels like Pickaboo and PriyoShop during the first quarter. Furthermore, the Order Status Visual exposed that although sales volumes remained relatively steady across the mid-year months, localized delivery friction points in smaller districts contributed to a steady accumulation of over 1,000 returned packages, signaling potential logistical gaps or courier performance drops in outlying divisions.

## STEP 5 - Show the Business Impact
The corporate executive team can utilize these interactive visual insights to drive immediate, high-yield digital modifications. Leadership can confidently optimize seasonal promotional budgets by heavily targeting adult female demographics via Pickaboo during historically validated high-velocity months like March, renegotiate shipping terms with logistical field partners in high-return areas to protect profit margins, and re-allocate inventory allocations to support regional demand hubs.

## SCREENSHORTS/DEMOS
Example:<img width="1223" height="627" alt="E-Commerce Business Analytics Dashboard" src="https://github.com/user-attachments/assets/2e786a78-bf00-4344-bc54-cb14004b48d8" />



