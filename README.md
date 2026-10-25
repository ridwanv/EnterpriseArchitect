# EnterpriseArchitect

A multi-tenant Blazor Server application built on Clean Architecture. The current checked-in implementation provides shared business-app modules for contacts, documents, products, picklists, tenant administration, identity, audit trails, and system logs; the repository uses the Clean Architecture Blazor solution structure.

## Build and run

Install the .NET SDK required by the solution, then run `dotnet build CleanArchitecture.Blazor.slnx` and `dotnet test CleanArchitecture.Blazor.slnx`. Run the UI from `src/Server.UI`.

Database migrators are included for SQL Server, PostgreSQL, and SQLite. Configure database and identity settings locally; do not commit secrets.
