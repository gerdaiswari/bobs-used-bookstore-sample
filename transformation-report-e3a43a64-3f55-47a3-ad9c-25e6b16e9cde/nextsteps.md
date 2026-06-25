# Next Steps

## Issues resolved
- Transformed Bookstore.Domain.csproj to net8.0
- Transformed Bookstore.Data.csproj to net8.0
- Transformed Bookstore.Web.csproj to net8.0
- Transformed Bookstore.Cdk.csproj to net8.0
- Transformed Bookstore.Domain.Tests.csproj to net8.0

## Overview

The transformation appears to have completed successfully. No build errors were detected across any of the projects in the solution:

- `Bookstore.Data`
- `Bookstore.Domain.Tests`
- `Bookstore.Cdk`
- `Bookstore.Web`
- `Bookstore.Domain`

The following steps outline how to validate, test, and deploy the migrated solution.

---

## 1. Restore Dependencies

Run a NuGet package restore to ensure all dependencies are resolved correctly before proceeding:

```bash
dotnet restore
```

Review the output for any warnings about deprecated or incompatible packages. If any packages are flagged, update them using:

```bash
dotnet add <project-path> package <PackageName>
```

---

## 2. Build the Entire Solution

Perform a full solution build to confirm there are no compilation issues:

```bash
dotnet build --configuration Release
```

Address any warnings that surface during the build, particularly those related to nullable reference types, deprecated APIs, or target framework compatibility.

---

## 3. Run the Domain Unit Tests

Execute the tests in `Bookstore.Domain.Tests` to verify that core business logic behaves as expected after the migration:

```bash
dotnet test app/Bookstore.Domain.Tests/Bookstore.Domain.Tests.csproj --configuration Release --verbosity normal
```

Review the test output carefully. Any failing tests should be investigated to determine whether they reflect a regression introduced during migration or a pre-existing issue.

---

## 4. Validate the Data Layer

The `Bookstore.Data` project likely contains database access logic such as Entity Framework Core migrations or repository implementations. Verify the following:

- **Check the target database provider** is correctly referenced (e.g., `Microsoft.EntityFrameworkCore.SqlServer`, `Npgsql`, or `Microsoft.EntityFrameworkCore.Sqlite`).
- **Apply or verify migrations** if Entity Framework Core is in use:

```bash
dotnet ef migrations list --project app/Bookstore.Data/Bookstore.Data.csproj
dotnet ef database update --project app/Bookstore.Data/Bookstore.Data.csproj
```

- Confirm that connection strings in `appsettings.json` or environment variables are correctly configured for the target environment.

---

## 5. Run and Validate the Web Application

Start the `Bookstore.Web` project locally and verify that the application runs as expected:

```bash
dotnet run --project app/Bookstore.Web/Bookstore.Web.csproj --configuration Release
```

Manually verify the following:

- Application startup completes without runtime exceptions.
- Key routes and pages load correctly.
- Database read and write operations function as expected.
- Any authentication or authorization flows work correctly.

Check the application logs for runtime errors or warnings that did not surface at build time.

---

## 6. Review the CDK Project

The `Bookstore.Cdk` project appears to define infrastructure. Review the following:

- Confirm that all CDK constructs reference the correct cross-platform compatible libraries.
- Validate that environment-specific configuration (regions, account IDs, resource names) is accurate for the target deployment environment.
- Perform a CDK synthesis to check for infrastructure definition errors:

```bash
cd app/Bookstore.Cdk
dotnet build
cdk synth
```

Review the synthesized CloudFormation template for correctness before deploying.

---

## 7. Check Target Framework Consistency

Verify that all projects in the solution are targeting the same or compatible .NET versions. Open each `.csproj` file and confirm the `<TargetFramework>` element is consistent, for example:

```xml
<TargetFramework>net8.0</TargetFramework>
```

Mismatched target frameworks can cause runtime compatibility issues even when the build succeeds.

---

## 8. Review Removed or Changed APIs

Cross-platform .NET migration from .NET Framework may have removed or altered certain APIs. Review the code for usage of the following common problem areas:

- `System.Web` namespace references (not available in .NET Core and later).
- `HttpContext` usage outside of the request pipeline.
- Windows-specific APIs such as the registry or certain cryptography providers.
- `ConfigurationManager` replaced by `Microsoft.Extensions.Configuration`.

Use the [.NET Upgrade Assistant compatibility analyzer](https://learn.microsoft.com/en-us/dotnet/core/porting/upgrade-assistant-overview) or the [Platform Compatibility Analyzer](https://learn.microsoft.com/en-us/dotnet/standard/analyzers/platform-compat-analyzer) to surface any remaining platform-specific code.

---

## 9. Deploy the Application

Once all validation steps pass, publish the application for deployment:

```bash
dotnet publish app/Bookstore.Web/Bookstore.Web.csproj --configuration Release --output ./publish
```

Verify the contents of the `./publish` directory and deploy to the target environment according to your infrastructure setup defined in `Bookstore.Cdk`.