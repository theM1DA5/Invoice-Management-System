# Invoice Management System

A console-based C++ project for creating and managing purchase and sales invoices. The system also maintains an in-memory product list and updates stock quantities based on invoice transactions.

## Features

### Invoice Management
- Create purchase and sales invoices.
- Record customer or supplier information.
- Set the invoice date manually or use the current date.
- Add multiple products to an invoice.
- Record product prices and quantities.
- Calculate the total amount, paid amount, and remaining balance.
- Edit and delete existing invoices.
- Search invoices by customer or supplier name, invoice ID, or date.
- Sort invoices by name, date, or reverse order.
- Display invoice details.

### Inventory Handling
- Store product category, name, serial number, purchase price, selling price, and quantity.
- Increase stock quantities when a purchase invoice is created.
- Decrease stock quantities when a sales invoice is created.
- Check available stock before adding products to sales invoices.

## Technologies

- C++
- C++ Standard Library
- STL `vector`
- Classes and objects
- Lambda expressions
- Basic date and time handling
- Windows Console API

## Project Structure

```text
Invoice Management System/
│
├── invoice.cpp
└── README.md
```

`invoice.cpp` contains the data structures, invoice operations, product-related functions, and the current test entry point.

## Requirements

- Windows operating system
- A C++ compiler with C++11 support or later
- A compiler environment that supports `windows.h` and `conio.h`

## Build and Run

Compile the source file with MinGW:

```bash
g++ -std=c++11 invoice.cpp -o invoice.exe
```

Run the program:

```bash
.\invoice.exe
```

## Current Limitations

- Data is stored in memory using `vector`. There is no file or database storage.
- All data is lost when the program exits.
- The main menu is defined but is not connected to a complete menu-driven application flow.
- The current `main()` function uses sample products and starts a single invoice creation flow.
- Direct product management is incomplete. The `edit_product()` function is only a placeholder.
- The separate `buy_product()` and `sell_product()` functions are not complete.
- Reports, system logs, and application settings are listed in the menu but are not implemented.

## Project Status

**Work in Progress**

The project contains several implemented invoice operations and basic inventory updates. However, the application flow and product management functions still require development and testing.
