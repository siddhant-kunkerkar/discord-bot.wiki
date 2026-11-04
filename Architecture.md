
# Architecture - Expense Tracker entry 

The application is organized into three logical layers:

## Discord Layer

Responsible for user interaction and command execution.

Functions:

- Receives user commands and attachments
- Handles Discord message events
- Validates command inputs
- Sends status and confirmation messages

## AI Processing Layer

Responsible for extracting and transforming expense data.

Functions:

- Processes receipt images
- Extracts structured expense information
- Identifies transaction details such as:
  - Date
  - Amount
  - Merchant
  - Payment Method
  - Category
- Converts extracted information into a standardized data format

## Data Layer

Responsible for data persistence and reporting.

Functions:

- Stores expense records
- Updates monthly expense workbooks
- Prevents duplicate entries
- Maintains reporting and summary data

---

# Expense Automation Workflow

## Input

The user submits one or more receipt images through Discord using the expense command.

## Processing

The bot analyzes the uploaded receipt images and extracts:

- Transaction date
- Merchant name
- Total amount
- Payment method
- Expense category
- Purchased items (when available)

## Validation

Before saving the transaction, the system performs several checks:

- Duplicate entry detection
- Missing or incomplete data validation
- Workbook integrity verification
- Category validation

## Output

Validated expense records are automatically added to the appropriate monthly expense workbook.

The user receives a confirmation message once processing is complete.
