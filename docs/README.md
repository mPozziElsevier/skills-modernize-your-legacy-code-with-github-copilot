# COBOL Account Management System Documentation

## Overview

This legacy COBOL system implements a basic account management application for handling student account operations including balance inquiries, credits, and debits. The system is designed with a modular architecture consisting of three main COBOL programs that work together to provide account functionality.

## System Architecture

The system follows a three-tier architecture:
- **Presentation Layer**: `main.cob` - User interface and menu system
- **Business Logic Layer**: `operations.cob` - Account operations and business rules
- **Data Access Layer**: `data.cob` - Data storage and retrieval operations

## COBOL Program Documentation

### 1. main.cob - Main Program (Entry Point)

**Purpose**: Serves as the primary entry point and user interface for the Account Management System.

**Key Functions**:
- Displays interactive menu system
- Handles user input and navigation
- Coordinates calls to the operations module
- Controls program flow and termination

**Program Structure**:
- **PROGRAM-ID**: `MainProgram`
- **Working Storage**: 
  - `USER-CHOICE` (PIC 9): Stores user menu selection
  - `CONTINUE-FLAG` (PIC X(3)): Controls main program loop

**Menu Options**:
1. **View Balance** - Calls operations program with 'TOTAL ' parameter
2. **Credit Account** - Calls operations program with 'CREDIT' parameter  
3. **Debit Account** - Calls operations program with 'DEBIT ' parameter
4. **Exit** - Terminates the application

**Business Rules**:
- Menu validation ensures only options 1-4 are accepted
- Invalid selections display error message and re-prompt user
- Program continues until user selects exit option

### 2. operations.cob - Operations Program (Business Logic)

**Purpose**: Handles all account operations including balance inquiries, credits, and debits with business rule enforcement.

**Key Functions**:
- Processes account balance inquiries
- Handles credit transactions
- Manages debit transactions with insufficient funds validation
- Coordinates with data program for balance persistence

**Program Structure**:
- **PROGRAM-ID**: `Operations`
- **Working Storage**:
  - `OPERATION-TYPE` (PIC X(6)): Stores the operation to perform
  - `AMOUNT` (PIC 9(6)V99): Stores transaction amounts
  - `FINAL-BALANCE` (PIC 9(6)V99): Working balance variable
- **Linkage Section**:
  - `PASSED-OPERATION` (PIC X(6)): Operation type passed from main program

**Operation Types**:
- **TOTAL** - Retrieves and displays current account balance
- **CREDIT** - Adds specified amount to account balance
- **DEBIT** - Subtracts specified amount from account balance

**Business Rules**:
- **Credit Operations**: No limit restrictions - any positive amount can be credited
- **Debit Operations**: Insufficient funds validation - debits are only processed if sufficient balance exists
- **Balance Display**: Shows current balance after each transaction
- **Data Persistence**: All balance changes are immediately written to storage

### 3. data.cob - Data Program (Data Access Layer)

**Purpose**: Manages account balance data storage and retrieval operations.

**Key Functions**:
- Reads current account balance from storage
- Writes updated balance to storage
- Maintains persistent balance data across program executions

**Program Structure**:
- **PROGRAM-ID**: `DataProgram`
- **Working Storage**:
  - `STORAGE-BALANCE` (PIC 9(6)V99): Persistent balance storage initialized to $1000.00
  - `OPERATION-TYPE` (PIC X(6)): Type of data operation to perform
- **Linkage Section**:
  - `PASSED-OPERATION` (PIC X(6)): Operation type (READ/WRITE)
  - `BALANCE` (PIC 9(6)V99): Balance value for read/write operations

**Data Operations**:
- **READ** - Returns current stored balance to calling program
- **WRITE** - Updates stored balance with new value

**Business Rules**:
- **Initial Balance**: New accounts start with $1000.00 default balance
- **Balance Persistence**: Balance is maintained in working storage during program execution
- **Data Integrity**: All balance updates go through this centralized data access layer

## Student Account Business Rules

### Account Initialization
- All student accounts are initialized with a default balance of $1000.00
- This represents the initial credit or scholarship amount provided to students

### Transaction Rules
1. **Credit Transactions**:
   - No maximum limit on credit amounts
   - All credits are immediately applied to account balance
   - Credits can be used for scholarships, financial aid, or account top-ups

2. **Debit Transactions**:
   - Cannot exceed available account balance (insufficient funds protection)
   - Debits represent student purchases, fees, or withdrawals
   - Failed debit attempts display clear error message to user

3. **Balance Inquiries**:
   - Real-time balance display
   - Shows balance after each successful transaction
   - Available to students at any time for account monitoring

### Data Format Specifications
- **Balance Format**: 9(6)V99 - Supports balances up to $9999.99 with two decimal places
- **Amount Format**: 9(6)V99 - Transaction amounts up to $9999.99 with two decimal places
- **Operation Codes**: 6-character fixed-length strings ('TOTAL ', 'CREDIT', 'DEBIT ', 'READ', 'WRITE')

## System Flow

1. **Program Startup**: `main.cob` displays menu and waits for user input
2. **Menu Selection**: User selects operation (1-4)
3. **Operation Dispatch**: Main program calls `operations.cob` with appropriate operation type
4. **Business Logic**: Operations program processes request and validates business rules
5. **Data Access**: Operations program calls `data.cob` for balance read/write operations
6. **Result Display**: Operations program displays transaction results to user
7. **Loop Control**: Main program returns to menu unless user selects exit

## Technical Notes

- **COBOL Standard**: Programs follow standard COBOL syntax and structure
- **Program Communication**: Uses CALL statements with USING parameters for inter-program communication
- **Data Types**: Utilizes COBOL PIC clauses for precise numeric and character data definition
- **Memory Management**: Working storage sections manage program-specific data
- **Error Handling**: Basic validation for insufficient funds and invalid menu selections

## Future Enhancement Opportunities

- Add student ID validation and multi-account support
- Implement transaction history logging
- Add date/time stamps to transactions
- Integrate with external database systems
- Add administrative functions for account management
- Implement transaction limits and daily spending caps

## System Data Flow Diagram

The following sequence diagram illustrates the data flow between the three COBOL programs for different operations:

```mermaid
sequenceDiagram
    participant User
    participant MainProgram as main.cob<br/>(MainProgram)
    participant Operations as operations.cob<br/>(Operations)
    participant DataProgram as data.cob<br/>(DataProgram)

    Note over User, DataProgram: Application Startup
    User->>MainProgram: Start Application
    MainProgram->>User: Display Menu<br/>(1-View Balance, 2-Credit, 3-Debit, 4-Exit)

    Note over User, DataProgram: View Balance Operation
    User->>MainProgram: Select Option 1 (View Balance)
    MainProgram->>Operations: CALL 'Operations' USING 'TOTAL '
    Operations->>DataProgram: CALL 'DataProgram' USING 'READ', balance
    DataProgram->>Operations: Return current balance ($1000.00)
    Operations->>User: Display "Current balance: $1000.00"
    Operations->>MainProgram: GOBACK
    MainProgram->>User: Display Menu Again

    Note over User, DataProgram: Credit Account Operation
    User->>MainProgram: Select Option 2 (Credit Account)
    MainProgram->>Operations: CALL 'Operations' USING 'CREDIT'
    Operations->>User: Prompt "Enter credit amount:"
    User->>Operations: Input Amount ($500.00)
    Operations->>DataProgram: CALL 'DataProgram' USING 'read', balance
    DataProgram->>Operations: Return current balance ($1000.00)
    Operations->>Operations: ADD $500.00 to balance ($1500.00)
    Operations->>DataProgram: CALL 'DataProgram' USING 'WRITE', $1500.00
    DataProgram->>DataProgram: Update STORAGE-BALANCE to $1500.00
    Operations->>User: Display "Amount credited. New balance: $1500.00"
    Operations->>MainProgram: GOBACK
    MainProgram->>User: Display Menu Again

    Note over User, DataProgram: Debit Account Operation (Sufficient Funds)
    User->>MainProgram: Select Option 3 (Debit Account)
    MainProgram->>Operations: CALL 'Operations' USING 'DEBIT '
    Operations->>User: Prompt "Enter debit amount:"
    User->>Operations: Input Amount ($200.00)
    Operations->>DataProgram: CALL 'DataProgram' USING 'read', balance
    DataProgram->>Operations: Return current balance ($1500.00)
    Operations->>Operations: Check if balance >= amount<br/>(1500.00 >= 200.00 = TRUE)
    Operations->>Operations: SUBTRACT $200.00 from balance ($1300.00)
    Operations->>DataProgram: CALL 'DataProgram' USING 'WRITE', $1300.00
    DataProgram->>DataProgram: Update STORAGE-BALANCE to $1300.00
    Operations->>User: Display "Amount debited. New balance: $1300.00"
    Operations->>MainProgram: GOBACK
    MainProgram->>User: Display Menu Again

    Note over User, DataProgram: Debit Account Operation (Insufficient Funds)
    User->>MainProgram: Select Option 3 (Debit Account)
    MainProgram->>Operations: CALL 'Operations' USING 'DEBIT '
    Operations->>User: Prompt "Enter debit amount:"
    User->>Operations: Input Amount ($2000.00)
    Operations->>DataProgram: CALL 'DataProgram' USING 'read', balance
    DataProgram->>Operations: Return current balance ($1300.00)
    Operations->>Operations: Check if balance >= amount<br/>(1300.00 >= 2000.00 = FALSE)
    Operations->>User: Display "Insufficient funds for this debit."
    Operations->>MainProgram: GOBACK
    MainProgram->>User: Display Menu Again

    Note over User, DataProgram: Exit Application
    User->>MainProgram: Select Option 4 (Exit)
    MainProgram->>MainProgram: Set CONTINUE-FLAG to 'NO'
    MainProgram->>User: Display "Exiting the program. Goodbye!"
    MainProgram->>MainProgram: STOP RUN
```

### Data Flow Key Points

1. **Menu-Driven Architecture**: The main program controls the user interface and dispatches operations based on user selections.

2. **Modular Communication**: Programs communicate using COBOL CALL statements with parameters passed via USING clauses.

3. **Centralized Data Management**: All balance operations go through the DataProgram, ensuring data consistency and single point of truth.

4. **Business Logic Validation**: The Operations program enforces business rules (like insufficient funds checking) before data updates.

5. **State Persistence**: Balance data persists in the DataProgram's working storage throughout the application session.

6. **Error Handling**: Invalid operations are handled gracefully with appropriate user feedback without affecting stored data.