# Bank Management System (C++)

A simple console-based bank management program that demonstrates basic account operations using a struct and an in-memory fixed-size array.

## Features
- Create new account
- Deposit and withdraw funds
- View account details
- Modify account information
- Delete account
- List all accounts
- Exit

## Requirements
- Windows console (uses conio.h and system("CLS"))
- C++ compiler (MSVC or MinGW)

## Build and Run (Windows/MinGW)
1. Save the code as `main.cpp`.
2. Compile:
    ```
    g++ -std=c++17 -O2 -Wall main.cpp -o BankManagementSystem
    ```
3. Run:
    ```
    BankManagementSystem.exe
    ```

## Usage
- Follow the on-screen menu (options 1–8).
- Accounts are stored in memory only (max 5 accounts).
- Account type: use `s` for saving, `c` for current.

## Notes and Limitations
- No data persistence (data lost on exit).
- Name and address use `cin >>` (no spaces). Prefer `getline` for full names/addresses.
- Uses `float` for currency (not ideal for money).
- `getch()` and `system("CLS")` are Windows-specific.

## Possible Improvements
- Replace fixed array with `std::vector` and add persistence (files/DB).
- Use `std::getline`, input validation, and robust error handling.
- Replace `float` with integer cents or `std::chrono`/`decimal` alternatives.
- Abstract UI and business logic; remove platform-specific calls.
- Add unit tests and logging.
