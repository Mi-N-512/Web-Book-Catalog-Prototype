<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/banner-dark.png">
    <img src="docs/images/banner-light.png" width="820" alt="Book Catalog Prototype: Defines a book database model and ASP.NET MVC/Identity foundation.">
  </picture>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/.NET-512bd4?logo=dotnet&logoColor=white" alt=".NET">
  <img src="https://img.shields.io/badge/ASP.NET%20Core-6e7681" alt="ASP.NET Core">
</p>

<p align="center">
  <a href="#see-it-in-action">See it in action</a> ·
  <a href="#main-features">Features</a> ·
  <a href="#build-and-run">Build and run</a>
</p>

Defines a book database model and ASP.NET MVC/Identity foundation.

## See it in action

<table>
  <tr>
    <td align="center" width="50%"><img src="docs/screenshots/home.png" width="400" alt="Home: The start page."></td>
    <td align="center" width="50%"><img src="docs/screenshots/register.png" width="400" alt="Register: The ASP.NET Identity sign-up page."></td>
  </tr>
  <tr>
    <td align="center"><b>Home.</b> The start page.</td>
    <td align="center"><b>Register.</b> The ASP.NET Identity sign-up page.</td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="docs/screenshots/login.png" width="400" alt="Login: The matching login page."></td>
  </tr>
  <tr>
    <td align="center"><b>Login.</b> The matching login page.</td>
  </tr>
</table>

<details>
<summary><b>About these pictures</b></summary>

- The pictures come from the real pages, running on a local computer.
- These are the standard ASP.NET pages. The book model and database exist, but there are no book pages to show yet.

</details>

## Main features

Defines a book database model and ASP.NET MVC/Identity foundation.

Book browsing and management routes are not implemented.

## Build and run

### Prerequisites and setup

Install a .NET SDK compatible with the target framework listed in the technical notes.  Clone the repository and run commands from its root.

#### Restore dependencies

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

#### Build

```powershell
dotnet build "BookStoreMVC.csproj"
```

#### Tests

No automated test project is included. A successful build is not a functional test.

#### Run

```powershell
dotnet run --project "BookStoreMVC.csproj" --no-launch-profile
```

### Good to know

- The committed migrations are older than the current model, so `dotnet-ef database update` stops with a "pending changes" message. Run `dotnet-ef migrations add SyncModel` first, then the update.
- The Bootstrap and jQuery files these pages link to are not stored in this repository, so a fresh clone looks unstyled. The pictures use the standard copies from the .NET template. To get the same look, run `dotnet new mvc -o ../template` and copy its `wwwroot/lib` folder into the project's `wwwroot`.

<details>
<summary><b>Technical notes</b></summary>

### Technology and architecture

- Language: C#.
- Framework: ASP.NET Core MVC.
- Application type: Web application.
- Target framework(s): net9.0.
- Build system: .NET SDK / MSBuild.

HTTP requests flow through controllers/page handlers and their model/service classes.

Entry points: `Program.cs`.

### Important structure

- `BookStoreMVC.csproj`
- `BookStoreMVC.sln`
- `Controllers/`
- `Areas/Identity/Pages/`
- `Models/`
- `Data/`
- `Views/`

### Environment and local configuration

- `ConnectionStrings__DefaultConnection`: supply a local value.

Configuration files: `appsettings.Development.json`, `appsettings.json`. Replace placeholder values locally; use environment variables for secret values. ASP.NET Core maps double underscores in environment variable names to nested configuration keys.

Example (PowerShell):

```powershell
$env:ConnectionStrings__DefaultConnection = "REPLACE_WITH_LOCAL_CONFIGURATION"
```

### Database, datasets and external systems

Requires a locally provisioned SQL Server database and your own connection string. Original machine database locations and credentials are excluded.

Included migrations:
- `Data/Migrations/00000000000000_CreateIdentitySchema.cs`

Install the matching major version of the `dotnet-ef` tool, then run `dotnet ef database update --project "BookStoreMVC.csproj"`.

### Verification

Build passed but no meaningful tests exist. Verified on Windows on 2026-09-10 using the declared project files. No automated test suite was present; compilation alone does not prove runtime behavior.

### Security and privacy

Original Git metadata, build output, dependency caches, user settings, deployment profiles and private signing material are excluded. Machine-specific configuration, embedded credentials and personal identifiers were removed or replaced where present. Required source, designer resources, migrations and assets remain in their original relative structure except privacy-safe identifier substitutions and companion-test grouping. Populate local credentials through the configuration described above; never commit real secrets. The ignore rules exclude local secret files. Third-party frontend assets are retained where the pages depend on them and marked as vendored.

</details>
