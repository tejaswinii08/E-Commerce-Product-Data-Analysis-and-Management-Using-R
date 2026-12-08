# 🛍️ Shopping Expense Analyzer – Shopping Spending and Budget Analysis

## 📌 Project Overview

Shopping Expense Analyzer is an interactive application developed using R Programming to track, analyze, and manage shopping expenses.

The application helps users understand their shopping habits, monitor spending patterns, calculate total expenses, and identify the categories where they spend the most money.

It provides useful insights through data analysis, statistical summaries, and interactive visualizations, helping users make better shopping and budgeting decisions.

## 🎯 Objectives

- Track and manage shopping expenses.
- Calculate total shopping expenditure.
- Analyze spending across different shopping categories.
- Identify the highest spending categories.
- Monitor shopping budgets.
- Understand monthly shopping patterns.
- Encourage better financial management.

## 🛠️ Technologies Used

- **R Programming** – Data analysis and calculations.
- **Shiny** – Interactive dashboard development.
- **shinydashboard** – Dashboard layout and design.
- **dplyr** – Data manipulation.
- **ggplot2** – Data visualization.
- **readr** – CSV data importing.

## ✨ Key Features

- **Dashboard:** Displays important shopping expense statistics.
- **Expense Tracking:** Records shopping expenses.
- **Category-wise Analysis:** Analyzes expenses across different product categories.
- **Total Spending:** Calculates overall shopping expenditure.
- **Highest Expense:** Identifies categories with the highest spending.
- **Monthly Analysis:** Helps understand monthly shopping patterns.
- **Budget Monitoring:** Compares shopping expenses with the planned budget.
- **Interactive Charts:** Presents shopping information through visualizations.
- **Expense Summary:** Provides an overview of shopping activities.

## 🛒 Shopping Categories

The application can analyze expenses across different categories:

| Category | Description |
|---|---|
| Clothing | Dresses, shirts, footwear |
| Groceries | Food and household essentials |
| Electronics | Gadgets and electronic products |
| Beauty | Skincare and personal care |
| Accessories | Watches, bags, jewellery |
| Home Essentials | Furniture and household products |
| Others | Miscellaneous shopping expenses |

## 📊 Dataset Details

The application uses a CSV dataset to store shopping expense information.

| Column | Description |
|---|---|
| Date | Date of purchase |
| Product | Name of the purchased item |
| Category | Shopping category |
| Quantity | Number of items purchased |
| Amount | Total purchase amount |

### Sample Dataset

| Date | Product | Category | Quantity | Amount |
|---|---|---|---:|---:|
| 01-12-2026 | Shirt | Clothing | 2 | 1200 |
| 02-12-2026 | Groceries | Groceries | 1 | 800 |
| 03-12-2026 | Headphones | Electronics | 1 | 1500 |
| 04-12-2026 | Face Wash | Beauty | 2 | 500 |
| 05-12-2026 | Handbag | Accessories | 1 | 900 |

*Sample data is provided for demonstration purposes.*

## 📁 Project Structure

```text
Shopping-Expense-Analyzer/
│
├── app.R
├── shopping_expenses.csv
└── README.md
```

## ⚙️ Installation and Setup

### Step 1: Install R and RStudio

Download and install R and RStudio on your computer.

### Step 2: Install Required Packages

Run the following commands in RStudio:

```r
install.packages("shiny")
install.packages("shinydashboard")
install.packages("ggplot2")
install.packages("dplyr")
install.packages("readr")
```

### Step 3: Download the Project

Clone or download this repository from GitHub.

### Step 4: Add the Dataset

Place the `shopping_expenses.csv` file in the project folder.

### Step 5: Run the Application

Open the project folder in RStudio and execute:

```r
shiny::runApp()
```

The application will open in your default web browser.

## 🌍 Applications

- Personal shopping expense management.
- Shopping budget planning.
- Category-wise spending analysis.
- Monthly expenditure monitoring.
- Identifying unnecessary expenses.
- Improving personal spending habits.

## 🔮 Future Enhancements

- AI-based shopping recommendations.
- Monthly and yearly spending reports.
- Product price comparison.
- Shopping budget alerts.
- Export reports as PDF or Excel.
- Shopping trend prediction.

## 👩‍💻 Developer

**Tejaswini B**

B.Tech – Artificial Intelligence and Data Science

## 📜 License

This project is developed for educational and academic purposes.
