# FatturaPA XML Generator

Automatic generator of synthetic Italian electronic invoices in **FatturaPA FPR12** format — the standard required by the Italian Revenue Agency (Agenzia delle Entrate) for B2B and B2G e-invoicing.

## What it does

- Generates **50 synthetic invoices** with randomized but structurally valid data
- Produces fully compliant XML following the FPR12 schema
- Covers all mandatory fields: seller/buyer details, line items, VAT, totals, payment info
- Output ready for validation against the official XSD schema

## Tech stack

- Python 3
- `xml.etree.ElementTree` — standard library XML builder
- `random` / `datetime` — synthetic data generation

## Usage

Open `notebook.ipynb` in Google Colab or Jupyter and run all cells. The notebook generates the XML files and prints a sample invoice structure.

## Topics

`python` `xml` `fatturapa` `e-invoicing` `italy` `fpr12` `automation`
