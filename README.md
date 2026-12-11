Generative AI for Data Science Lab

A collection of three real-world data science exercises demonstrating how structured prompt engineering, iterative refinement, and validation improve AI-generated Python and SQL solutions.

Repository Contents

File

Scenario

Core Focus

scenario_1_retail_inventory.ipynb

Retail Inventory Analysis

Inventory turnover rates, slow-moving SKU detection, stockout risk prediction, and a 2×2 management dashboard

scenario_2_website_analytics_debug.ipynb

Website Analytics Debug

Root-cause debugging of session-grain aggregation bugs, UTC timestamp duration calculation, defensive validation, and summary plots

scenario_3_customer_segmentation.ipynb

Customer Segmentation Query

SQL query optimization using CTEs, SARGable date filtering, NTILE(5) / PERCENT_RANK() top-20% segmentation, and preference trend aggregation

Prompt Engineering & Development Workflow

Each notebook follows the lab's iterative framework:

Initial Prompt (# Your Prompt) — Establishes an expert role, schema/context, task requirements, and explicit constraints.

Baseline Output (# Generated Code) — Captures the first AI-generated draft to establish a benchmark.

Iterative Refinement (# Follow-up Prompts) — Targets edge cases, schema validation, error handling, query optimization, and visualization upgrades.

Verified Solution (# Final Solution) — Executable, self-contained code tested against realistic sample datasets (including an in-memory SQLite database for Scenario 3).

Discussion — Analyzes how prompt framing affected date handling, validation, optimization, and visualization choices.

Getting Started

Prerequisites

Python 3.10+

pandas, numpy, matplotlib, seaborn (plus sqlite3 from the Python standard library)

Running the Notebooks

Clone this repository:

git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>



