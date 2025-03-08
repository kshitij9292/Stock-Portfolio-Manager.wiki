# Stock Portfolio Manager Wiki
![image](https://github.com/user-attachments/assets/3e623115-cc1d-46a7-8a5c-90cc8a8fbada)
Welcome to the Stock Portfolio Manager Wiki! This documentation provides detailed information about the project, including installation, usage, and development guidelines.

## Pages
- [Installation](https://github.com/your-username/Stock-Portfolio-Manager/wiki/Installation)
- [Usage](https://github.com/your-username/Stock-Portfolio-Manager/wiki/Usage)
- [FAQ](https://github.com/your-username/Stock-Portfolio-Manager/wiki/FAQ)
- [Development](https://github.com/your-username/Stock-Portfolio-Manager/wiki/Development)

# Installation

Follow these steps to set up the Stock Portfolio Manager on your local machine.

## Prerequisites
- Python 3.x
- Git

## Steps
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/Stock-Portfolio-Manager.git

pip install -r requirements.txt

python stock_tracker.py


**Usage Page**:
```markdown
# Usage

This guide explains how to use the Stock Portfolio Manager application.

## Adding a Stock
1. Enter the stock symbol in the "Stock Symbol" field.
2. Click "Fetch Price" to get the current price.
3. Set the entry price, quantity, stop-loss, and target.
4. Click "Add Stock" to add it to your portfolio.

## Editing a Stock
1. Right-click on a stock in the list and select "Edit".
2. Update the details and click "Update Stock".

## Deleting a Stock
1. Right-click on a stock in the list and select "Delete".
2. Confirm the deletion.

# FAQ

### Q: How do I fetch the current stock price?
A: Enter the stock symbol and click "Fetch Price". The application will retrieve the latest price from Google Finance.

### Q: Can I use this for international stocks?
A: Currently, the application supports stocks listed on the NSE (National Stock Exchange of India). You can modify the code to support other exchanges.

### Q: How do I reset the database?
A: Delete the `stocks.db` file in the project folder. The application will create a new database when you run it again.


# Development

This page provides guidelines for contributing to the Stock Portfolio Manager project.

## Setting Up
1. Fork the repository.
2. Clone your fork:
   ```bash
   git clone https://github.com/your-username/Stock-Portfolio-Manager.git
