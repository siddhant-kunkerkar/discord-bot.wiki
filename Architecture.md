# Architecture

Current Workflow

Receipt Image
    ↓
Discord Bot
    ↓
Command Processing
    ↓
AI Extraction
    ↓
Validation Layer
    ↓
Google Sheets Integration
    ↓
Expense Database


# Discord Layer:

> User interaction
> Command processing

AI Layer:
> Receipt parsing
> Data transformation

Data Layer:
Storage
Reporting
Historical records

# Expense Automation Workflow 
## Input User uploads: - Receipt image - Multiple receipts 
## Processing The bot: 
1. Extracts text 
2. Detects amount 
3. Detects vendor 
4. Detects date 
5. Detects payment method 

## Validation Checks: 
- Duplicate entries 
- Missing data 
- Sheet integrity 

## Output 
Expense added to monthly workbook.