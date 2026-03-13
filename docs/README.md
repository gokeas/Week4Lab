# COBOL Student Account Management System

This project contains a COBOL-based system for managing student accounts, including balance viewing, crediting, and debiting operations.

## COBOL Files Overview

### data.cob
**Purpose**: Serves as the data storage module for the account management system.

**Key Functions**:
- Stores the current account balance in working storage
- Provides read/write operations for balance data through linkage section
- Handles 'READ' and 'WRITE' operations to retrieve or update the balance

**Business Rules**:
- Initial account balance is set to $1000.00
- Balance is stored as a 6-digit number with 2 decimal places (PIC 9(6)V99)

### main.cob
**Purpose**: Main entry point and user interface for the student account management system.

**Key Functions**:
- Displays a menu-driven interface for account operations
- Accepts user input for operation selection
- Calls the Operations program with appropriate parameters based on user choice
- Handles program exit functionality

**Menu Options**:
1. View Balance - Displays current account balance
2. Credit Account - Adds funds to the account
3. Debit Account - Subtracts funds from the account (if sufficient balance exists)
4. Exit - Terminates the program

### operations.cob
**Purpose**: Handles all account operation logic including crediting, debiting, and balance inquiries.

**Key Functions**:
- Processes 'TOTAL' operation to display current balance
- Handles 'CREDIT' operation to add funds to account
- Manages 'DEBIT' operation with balance validation
- Interfaces with the data storage module for balance operations

**Business Rules**:
- **Credit Operation**: Allows adding any positive amount to the account balance
- **Debit Operation**: Only allows debiting if the account has sufficient funds
  - If debit amount exceeds current balance, displays "Insufficient funds" message
  - Debit amount must be less than or equal to current balance
- **Balance Display**: Shows current balance with appropriate formatting
- All monetary values use 6-digit format with 2 decimal places (PIC 9(6)V99)

## System Architecture

The system follows a modular design with three main components:
1. **Main Program** (main.cob) - User interface and program flow control
2. **Operations Module** (operations.cob) - Business logic for account operations
3. **Data Module** (data.cob) - Data persistence and storage operations

Programs communicate through CALL statements and linkage sections, maintaining separation of concerns between UI, business logic, and data storage.

## Usage

To run the system:
1. Compile all COBOL programs
2. Execute the main program (MainProgram)
3. Follow the menu prompts to perform account operations

## Business Rules Summary

- Student accounts start with an initial balance of $1000.00
- Accounts can be credited with any positive amount
- Accounts can only be debited if sufficient funds are available
- All transactions are processed immediately with balance updates
- The system prevents overdrafts by validating debit amounts against current balance

## Sequence Diagram

```mermaid
sequenceDiagram
    participant User
    participant MainProgram
    participant Operations
    participant DataProgram

    loop Until Exit
        MainProgram->>User: Display menu options
        User->>MainProgram: Select operation (1-4)
        alt View Balance (1)
            MainProgram->>Operations: CALL 'Operations' USING 'TOTAL '
            Operations->>DataProgram: CALL 'DataProgram' USING 'READ', BALANCE
            DataProgram-->>Operations: Return current balance
            Operations->>User: Display current balance
        else Credit Account (2)
            MainProgram->>Operations: CALL 'Operations' USING 'CREDIT'
            Operations->>User: Prompt for credit amount
            User->>Operations: Enter amount
            Operations->>DataProgram: CALL 'DataProgram' USING 'READ', BALANCE
            DataProgram-->>Operations: Return current balance
            Operations->>Operations: Add amount to balance
            Operations->>DataProgram: CALL 'DataProgram' USING 'WRITE', BALANCE
            Operations->>User: Display new balance
        else Debit Account (3)
            MainProgram->>Operations: CALL 'Operations' USING 'DEBIT '
            Operations->>User: Prompt for debit amount
            User->>Operations: Enter amount
            Operations->>DataProgram: CALL 'DataProgram' USING 'READ', BALANCE
            DataProgram-->>Operations: Return current balance
            alt Sufficient Funds
                Operations->>Operations: Subtract amount from balance
                Operations->>DataProgram: CALL 'DataProgram' USING 'WRITE', BALANCE
                Operations->>User: Display new balance
            else Insufficient Funds
                Operations->>User: Display "Insufficient funds"
            end
        else Exit (4)
            MainProgram->>MainProgram: Set exit flag
        end
    end
    MainProgram->>User: Display exit message
```