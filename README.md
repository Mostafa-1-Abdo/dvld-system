<div align="center">

<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/logo-dark.svg" />
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/logo-light.svg" />
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.gif" />
  <source media="(prefers-color-scheme: light)" srcset="assets/logo-light.gif" />
  <img src="assets/logo-light.gif" alt="DVLD System logo" width="500" />
</picture>

# DVLD System

Windows desktop software for managing driving license applications, people, and user accounts.

![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![.NET Framework](https://img.shields.io/badge/.NET_Framework-4.8-512BD4?style=flat-square)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![Windows Forms](https://img.shields.io/badge/Windows_Forms-0078D4?style=flat-square)
![Status](https://img.shields.io/badge/Status-In_Development-EAB747?style=flat-square&labelColor=12283D)

[Overview](#overview) · [Modules](#modules) · [Architecture](#architecture) · [Database](#database-design) · [Getting Started](#getting-started)

</div>

## Overview

DVLD is a desktop administration system developed as the project for Course 19 of the [Programming Advices roadmap](https://github.com/Mostafa-1-Abdo/programming-advices-roadmap). It models the workflows of a driving and vehicle licensing department, from maintaining personal records and system users to managing service types, license applications, and driving tests.

The project emphasizes object-oriented design, relational data modeling, reusable Windows Forms controls, and separation of presentation, business logic, and data access. It is under active development; complete licensing workflows are not yet available.

## Modules

| Module | Scope | Status |
| --- | --- | --- |
| People | Personal records, national ID lookup, filtering, add/edit/details, and photo handling | Implemented |
| Users | Account management, person-linked user records, login, active-account checks, and password changes | Implemented |
| Application types | Service definitions, titles, and fees | Implemented |
| Test types | Driving test definitions, descriptions, and fees | Implemented |
| License classes | License-class data and business models | Foundation |
| Applications | Application persistence, fees, and lifecycle transitions | In development |
| Local license applications | Data access and request representation | In development |
| Tests and appointments | Scheduling, test attempts, and results | Planned |
| Drivers and licenses | Driver records, license issuance, renewal, replacement, and international licenses | Planned |

## Architecture

The system uses three layers, each maintained as a separate C# project. DTOs transfer data across layers, while business objects keep domain rules independent of UI controls and SQL queries.

```mermaid
flowchart LR
    UI["Presentation<br/>DVLD.UI"] --> LOGIC["Business logic<br/>DVLD.Logic"]
    LOGIC --> DATA["Data access<br/>DVLD.Data"]
    DATA --> DB[("SQL Server")]
```

| Layer | Responsibility |
| --- | --- |
| [DVLD.UI](DVLD.UI/) | Windows Forms screens, reusable controls, validation, and centralized messages |
| [DVLD.Logic](DVLD.Logic/) | Domain entities, application state transitions, and business operations |
| [DVLD.Data](DVLD.Data/) | ADO.NET data access, parameterized SQL commands, DTOs, and query results |

Person and user records are modeled separately, with system accounts linked to people. The base application model manages its lifecycle through explicit status transitions.

## Database Design

The SQL Server schema contains 14 core tables covering people, user accounts, drivers, application and test types, license classes, applications, tests, appointments, and local and international licenses. The design includes primary and foreign keys for related records.

| Artifact | Purpose |
| --- | --- |
| [ERD](Database/ERD.pdf) · [Editable diagram](Database/ERD.drawio) | Entity relationships and domain structure |
| [Relational schema](Database/RS.pdf) · [Editable diagram](Database/RS.drawio) | Tables, attributes, and relationships |
| [SQL implementation](Database/Database-Implementation.sql) | Database table definitions |

## Getting Started

### Prerequisites

- Windows with Visual Studio and the .NET desktop development workload.
- .NET Framework 4.8 development/targeting pack.
- Microsoft SQL Server and SQL Server Management Studio (or an equivalent SQL client).

```bash
git clone https://github.com/Mostafa-1-Abdo/dvld-system.git
```

1. Open [DVLD.UI.slnx](DVLD.UI/DVLD.UI.slnx) in Visual Studio. It includes all three projects.
2. Create a local database named `DVLD` and run the [database implementation script](Database/Database-Implementation.sql) against it.
3. Configure the database connection for your local instance in the data access layer. Do not commit real credentials.
4. Supply the lookup data, practice user account, and management views required by the application. The repository includes the table schema, but not a complete database backup or seeded setup; a fresh clone is not ready to run against an empty database.
5. Set `DVLD.UI` as the startup project, then build and run.

## Project Structure

```text
dvld-system/
├── DVLD.UI/       # Windows Forms presentation layer
├── DVLD.Logic/    # Domain and business logic
├── DVLD.Data/     # SQL Server access and DTOs
└── Database/      # SQL schema and database diagrams
```

## Development Status

The foundation and administrative modules are implemented. Current development focuses on the application workflow before extending the system to driving test appointments and license issuance.

This is an educational software engineering project, not an official licensing service.
