# AI Document Checker for Accounts Staff

Python Capstone Project Proposal – Track B (Product)

**Student** Maheen Fatima

## Problem and target users

I propose a Python application that helps accounts and procurement staff check purchase orders (POs) before entering them into Odoo. The project will test whether automated extraction and arithmetic checks can reduce the time staff spend reviewing scanned orders and identifying discrepancies.

## Preliminary evidence and user validation

Earlier OCR prototype tests showed that line items could be missed in document images. A prior finance workflow discussion also identified manual signing and Odoo approval as existing review steps. Before development, I will interview five accounts or procurement staff to confirm which PO checks take the most time and cause rework. Interview findings are pending.

## Existing solutions and product opportunity

Docparser uses configurable rules to extract PO line items. Nanonets combines extraction with validation and approval workflows. Veryfi provides an OCR API for structured PO data. [Docparser](https://docparser.com/solutions/purchase-order-automation/), [Nanonets](https://nanonets.com/ocr-api/purchase-order-ocr), and [Veryfi](https://www.veryfi.com/purchase-order-ocr-api/).

The proposed application gives small finance teams a local review screen that shows the printed amount, recalculated amount, and difference together. The potential buyer is a finance manager seeking a simple pre-entry check without per-document API charges.

## Proposed product

A Python Streamlit application will use a locally run optical character recognition (OCR) model to extract the PO number, supplier, quantities, unit prices, and amounts from one-page PDFs or images. It will recalculate line totals and subtotals using decimal arithmetic, flag discrepancies and unreadable fields, and allow users to correct values against the source before exporting to Excel.

## Evaluation and success criteria

At least five real users will compare manual and assisted review on equivalent samples. The targets are a 25% reduction in median review time and detection of at least 90% of known discrepancies. Numeric extraction accuracy will be measured before user corrections against a verified answer key.

## Delivery plan and fallback

**19 November proposal deadline** — Submit the PDF and GitHub link by 11:59 p.m. with PROPOSAL.md pushed.

**4 December checkpoint** — Demonstrate upload, OCR, and discrepancy flags for one layout.

**18 December final** — Complete Excel export, user testing, and the product report.

**Fallback** — Retain one supported layout with editable fields and arithmetic checks.

**GitHub repository** [github.com/maheen-tech-ops/Python-Project](https://github.com/maheen-tech-ops/Python-Project)
