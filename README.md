# Web Book Catalog Prototype

Defines a book database model and ASP.NET MVC/Identity foundation.

## Implemented behavior and limitations

Defines a book database model and ASP.NET MVC/Identity foundation.

Book browsing and management routes are not implemented. Live database/storage workflows were not exercised because external services and local credentials were not supplied.

## Technology and architecture

- Language: C#.
- Framework: ASP.NET Core MVC.
- Application type: Web application.
- Target framework(s): net9.0.
- Build system: .NET SDK / MSBuild.

HTTP requests flow through controllers/page handlers and their model/service classes.

Entry points: `Program.cs`.

## Important structure

- `BookStoreMVC.csproj`
- `BookStoreMVC.sln`
- `Controllers/`
- `Areas/Identity/Pages/`
- `Models/`
- `Data/`
- `Views/`

## Prerequisites and setup

Install a .NET SDK compatible with the target framework listed above.  Clone the repository and run commands from its root.

### Restore dependencies

```powershell
dotnet restore "BookStoreMVC.csproj"
```

Declared dependencies:

- `Microsoft.AspNetCore.Diagnostics.EntityFrameworkCore` 9.0.1
- `Microsoft.AspNetCore.Identity.EntityFrameworkCore` 9.0.1
- `Microsoft.AspNetCore.Identity.UI` 9.0.1
- `Microsoft.EntityFrameworkCore.SqlServer` 9.0.1
- `Microsoft.EntityFrameworkCore.Tools` 9.0.1
- `Microsoft.VisualStudio.Web.CodeGeneration.Design` 9.0.0

### Build

```powershell
dotnet build "BookStoreMVC.csproj"
```

### Tests

No automated test project is included. A successful build is not a functional test.

### Run

```powershell
dotnet run --project "BookStoreMVC.csproj" --no-launch-profile
```

## Environment and local configuration

- `ConnectionStrings__DefaultConnection`: supply a local value.

Configuration files: `appsettings.Development.json`, `appsettings.json`. Replace placeholder values locally; use environment variables for secret values. ASP.NET Core maps double underscores in environment variable names to nested configuration keys.

Example (PowerShell):

```powershell
$env:ConnectionStrings__DefaultConnection = "REPLACE_WITH_LOCAL_CONFIGURATION"
```

## Database, datasets and external systems

Requires a locally provisioned SQL Server database and your own connection string. Original machine database locations and credentials are excluded.

Included migrations:
- `Data/Migrations/00000000000000_CreateIdentitySchema.cs`

Install the matching major version of the `dotnet-ef` tool, then run `dotnet ef database update --project "BookStoreMVC.csproj"`.

## Verification

Build passed but no meaningful tests exist. Verified on Windows on 2026-09-10 using the declared project files. No automated test suite was present; compilation alone does not prove runtime behavior.

## Security and privacy

Original Git metadata, build output, dependency caches, user settings, deployment profiles and private signing material are excluded. Machine-specific configuration, embedded credentials and personal identifiers were removed or replaced where present. Required source, designer resources, migrations and assets remain in their original relative structure except privacy-safe identifier substitutions and companion-test grouping. Populate local credentials through the configuration described above; never commit real secrets. The ignore rules exclude local secret files. Third-party frontend assets are retained where the pages depend on them and marked as vendored.
