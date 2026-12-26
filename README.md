<p align="center">
  <img src="assets/card.svg" alt="Hospital_CNPM — Desktop hospital system" width="100%">
</p>

# Hospital_CNPM

Desktop hospital management system built with C# WinForms, split into UI, business
logic and data-access tiers with Entity Framework Core.

## Modules

- **Login** — shared login for staff roles
- **Admin** — account and staff administration
- **Doctor room** — examination room workflows
- **Reception** — patient reception and assignment
- **Pharmacist** — prescriptions and medicine handling
- **Cashier** — invoices and payments

Domain model lives in `DTO/` (Account, BacSi, BenhAn, BenhNhan, ChiTietBenhAn,
ChiTietDonThuoc, ChiTietHoaDon, ...); business rules in `BusinessLogicTier/`
(`AdminBUS`, `CashierBUS`, `DoctorRoomBUS`, `LoginBUS`, `PharmacistBUS`,
`ReceptionBUS`); EF Core `DbContext`s in `DataAccessTier/`.

## Tech stack

C# · .NET WinForms · Entity Framework Core · Visual Studio solution
(`BacSi_CNPM.sln`) · An installer project (`Setup7/`)

## Structure

```
BacSi_CNPM.sln
BacSi_CNPM/            WinForms UI project (Hospital.csproj): Program.cs, Views, User_Controls, Resources
BusinessLogicTier/     BUS classes per role
DataAccessTier/        DbContexts per entity
DTO/                   entities / data transfer objects
Setup7/                Visual Studio installer project
```

## Getting started

1. Open `BacSi_CNPM.sln` in Visual Studio (Windows).
2. Create a SQL Server database matching the EF Core `DbContext`s in
   `DataAccessTier/` (a seed/backup script is not included in the repo) and update
   the connection string in `DataAccessTier/DBConnection.cs`.
3. Build and run `BacSi_CNPM` (set as the startup project).

> The UI is Windows-only (WinForms).

## License

MIT
