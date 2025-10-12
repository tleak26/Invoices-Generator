# Invoices PDF Generator

A Python project that automatically generates **PDF invoices** from Excel files.  
Each Excel file contains purchase data, and the script creates a professional PDF invoice for each file.

---

## Features

- Reads all Excel files in the `invoices/` folder.
- Automatically generates PDFs in the `PDFs/` folder.
- Includes:
  - Invoice number and date
  - Table of purchased products
  - Total price
  - Company name and logo
- Supports multiple Excel invoices at once.
- Clean and professional layout using **FPDF**.

---

## Project Structure

.
├── main.py # Script to generate PDFs
├── invoices/ # Folder containing Excel invoice files
├── PDFs/ # Output folder for generated PDF invoices
├── pythonhow.png # Company logo
├── README.md

---

## Requirements

- Python 3.7+
- [pandas](https://pypi.org/project/pandas/) (for Excel reading)
- [fpdf](https://pypi.org/project/fpdf/) (for PDF generation)
- [openpyxl](https://pypi.org/project/openpyxl/) (to read `.xlsx` files)

Install dependencies with:

```bash
pip install pandas fpdf openpyxl

Usage

Place all your Excel invoices in the invoices/ folder.

Each Excel file should be named as InvoiceNumber-Date.xlsx, for example: 1001-2025-10-11.xlsx.
Each file should have a sheet named "Sheet 1" with these columns:
product_id
product_name
amount_purchased
price_per_unit
total_price

Make sure the logo file pythonhow.png is in the project root.
Run the script:

python main.py

PDFs will be generated automatically in the PDFs/ folder, one PDF per Excel file.

How It Works

The script uses glob to find all .xlsx files in invoices/.
For each file:
Reads invoice data with pandas.
Creates a new PDF page for the invoice.
Writes the invoice number, date, table of products, total price, and company branding.
Saves the PDF in the PDFs/ folder.

Example

If the file invoices/1001-2025-10-11.xlsx contains:

product_id	product_name	amount_purchased	price_per_unit	total_price
101	Keyboard	2	25	50
102	Mouse	1	15	15

The generated PDF will include:
Invoice nr. 1001
Date: 2025-10-11
Table with products, quantities, prices, and total sum (65)
Company logo and name (PythonHow)

