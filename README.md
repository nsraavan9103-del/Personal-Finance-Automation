# Automated Finance Dashboard

An interactive, automated personal finance dashboard built with Python and Streamlit. This application allows you to easily upload your bank statements (in CSV format), analyze your spending habits, and securely categorize your everyday expenses using dynamic keyword-based matching.

## Features

- **CSV Upload System**: Quickly upload and read bank statements.
- **Automated Categorization**: Smart keyword matching continuously categorizes your transactions based on previous inputs.
- **Dynamic Category Management**: Easily add new categories or remove outdated ones directly from the web interface. 
- **Interactive Data Editing**: Review your unmapped expenses and manually correct their categories. Doing so "teaches" the app to catch these keywords for the future.
- **Visual Analytics**: Get an instant summary of your financial health through interactive Plotly pie charts and data grids.
- **Dual Tracking**: Separate tabs to conveniently review both your Expenses (Debits) and Payments/Incomes (Credits).

## Prerequisites

Ensure you have Python 3.7+ installed on your system. This project relies on the following Python packages:
- `streamlit`
- `pandas`
- `plotly`

## Installation

1. Clone or download this repository to your local machine.
2. Open your terminal or command prompt inside the project folder.
3. Install the necessary dependencies by running:
   ```bash
   pip install streamlit pandas plotly
   ```

## Usage

1. In your terminal, verify you are in the project folder containing `FACode.py`.
2. Run the Streamlit application with the following command:
   ```bash
   streamlit run FACode.py
   ```
3. A local server will start and the dashboard should automatically open in your default web browser (typically at `http://localhost:8501`).
4. Upload the provided `sample_bank_statement.csv` file (or your own bank statements) using the file uploader to see your financial analytics instantly.

## Included Files

- `FACode.py`: The main Python runtime script containing the UI and logic.
- `categories.json`: A local JSON configuration file that remembers your custom expense categories and matching rules. 
- `sample_bank_statement.csv`: A sample dummy statement to test the upload and analytical systems.
- `Dashboard *.png`: Reference screenshots showcasing the data visualizations and UI.

## Note on Data Privacy

This application is designed to run **100% locally** on your machine. Your uploaded CSV finance files are processed in your device's memory and are never uploaded to external servers, ensuring your financial data remains completely private. 

*If you upload this project to a public repository like GitHub, be careful not to commit your actual bank statements! The included `.gitignore` file comes pre-configured with rules to help prevent accidental database/CSV uploads.*
