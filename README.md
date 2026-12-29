Car Repair and Servicing

A Windows desktop application for managing car workshop service bookings. Built with C# and Windows Forms, it uses SQL Server to store users, services and bookings.

## Features

| Role | Features |
| --- | --- |
| Customer | Register, log in, select multiple services, view the total, mark a booking as urgent and track booking status. |
| Admin | View bookings, prioritize emergency jobs, update status and add services with prices. |
| Super Admin | View users and manage admin accounts. |

Emergency bookings include a one-time charge of Tk 500. Booking statuses are Pending, In Progress and Completed.

## Requirements

- Windows
- .NET 10 SDK
- Visual Studio with the .NET desktop development workload
- Microsoft SQL Server and SQL Server Management Studio (SSMS)

## Getting started

1. Extract the project archive.
2. Open `database.sql` in SSMS and run it against your SQL Server instance to create the `CarServiceDB` database and sample services.
3. Open `CarService.slnx` in Visual Studio.
4. In `DB.cs`, update the server name in the connection string to match your SQL Server instance. The project uses Windows authentication by default.
5. Restore NuGet packages if prompted, then press **F5** to run the application.

Customers can create accounts from the registration screen. Admin accounts are created from the super admin dashboard.

## Booking workflow

1. A customer registers or logs in.
2. The customer selects services, enters the car number and submits the booking.
3. An admin reviews the booking and updates its status.
4. The customer views the updated status in their booking list.

## Project structure

| File | Purpose |
| --- | --- |
| `Program.cs` | Application entry point |
| `DB.cs` | Database access |
| `LoginForm.cs`, `RegisterForm.cs` | Login and customer registration |
| `CustomerForm.cs` | Customer dashboard |
| `AdminForm.cs` | Admin dashboard |
| `SuperAdminForm.cs` | Super admin dashboard |
| `Theme.cs` | Shared styling |
| `database.sql` | Database setup |

## Database overview

- **Users** stores user accounts and roles.
- **Services** stores service names and prices.
- **Bookings** stores booking details, status and emergency charges.
- **BookingItems** links bookings to selected services and records their prices at booking time.

## Technology

- C# and Windows Forms
- .NET 10
- SQL Server
- ADO.NET with System.Data.SqlClient

## Planned improvements

- Password hashing
- Booking invoice printing
- Booking search
- Monthly income reports

## Author

Abdul Munaim
