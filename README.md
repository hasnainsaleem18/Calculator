# Calculator with SQL Server History

A macOS desktop calculator written in C# (Xamarin.Mac) that saves every calculation to a Microsoft SQL Server database.

## Operations
| Panel | Inputs | Operations | Saved to |
|---|---|---|---|
| Two numbers | two | add, subtract, multiply, divide | `Addition_Table`, `Subtraction_Table`, `Multiplication_Table`, `Division_Table` |
| One number | one | square, square root | `Square_Table`, `SquareRoot_Table` |

The app only inserts records. `ConnectAndQuery()` shows how to read them back but is not called.

## Setup
**Requirements:** macOS 10.14+, Visual Studio for Mac with Xamarin.Mac, and SQL Server.

> Visual Studio for Mac and Xamarin have been retired by Microsoft, so building this may need an older toolchain.

1. Create the database. The repository has no schema file; this matches the queries in the code:
```sql
CREATE DATABASE CalculatorDB;
GO
USE CalculatorDB;
CREATE TABLE Addition_Table       (Operand1 FLOAT, Operand2 FLOAT, Result NVARCHAR(50));
CREATE TABLE Subtraction_Table    (Operand1 FLOAT, Operand2 FLOAT, Result NVARCHAR(50));
CREATE TABLE Multiplication_Table (Operand1 FLOAT, Operand2 FLOAT, Result NVARCHAR(50));
CREATE TABLE Division_Table       (Operand1 FLOAT, Operand2 FLOAT, Result NVARCHAR(50));
CREATE TABLE Square_Table         (Operand FLOAT, Result NVARCHAR(50));
CREATE TABLE SquareRoot_Table     (Operand FLOAT, Result NVARCHAR(50));
```
2. Set your own server and credentials in the `connectionString` field of `ViewController.cs`.
3. Open `CaluclatorAssignment.sln`, build and run.

## Layout
| Path | Contents |
|---|---|
| `CaluclatorAssignment/ViewController.cs` | Calculation and database logic |
| `CaluclatorAssignment/Main.storyboard` | User interface |
| `CaluclatorAssignment/Main.cs`, `AppDelegate.cs` | App startup |
| `CaluclatorAssignment/bin`, `obj`, `packages/` | Committed build output and the `System.Data.SqlClient` 4.8.6 package |

Inputs must be numbers; non-numeric text is not handled.
