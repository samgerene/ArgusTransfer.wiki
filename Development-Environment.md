## Development Environment

### IDE

The core development team uses **JetBrains Rider**. The solution includes a `.DotSettings` file with the team's preferred code styles and formatting rules.

**Visual Studio 2022** is also supported.

### SDK

ArgusTransfer targets **.NET 10.0**. Install the [.NET 10.0 SDK](https://dotnet.microsoft.com/download) or later.

### NuGet

NuGet is used to manage dependencies. Packages are available on [nuget.org](https://www.nuget.org).

### Build and Test Commands

```bash
# Build the solution
dotnet build ArgusTransfer.sln

# Run all tests
dotnet test ArgusTransfer.sln

# Run tests with code coverage
dotnet test ArgusTransfer.sln --no-restore --no-build --verbosity normal \
    /p:CollectCoverage=true \
    /p:CoverletOutput="../CoverageResults/" \
    /p:MergeWith="../CoverageResults/coverage.json" \
    /p:CoverletOutputFormat="opencover,json"

# Run a single test by name
dotnet test ArgusTransfer.Tests --filter "FullyQualifiedName~Verify_that_HealthEndPoint_can_be_read"

# Check formatting
dotnet format ArgusTransfer.sln --verify-no-changes

# Build with warnings as errors (final verification)
dotnet build ArgusTransfer.sln -warnaserror
```

### Code Conventions

- **Language**: C# with LangVersion 14.0
- **Explicit usings**: `ImplicitUsings` is disabled -- all `using` directives must be written explicitly
- **Nullable**: disabled in both the main project and tests
- **XML doc comments**: required on all public types and members
- **License header**: every `.cs` file starts with the Apache-2.0 copyright block
- **Testing framework**: NUnit with `Assert.That` syntax
- **Test class naming**: `{ClassName}TestFixture`
- **Test method naming**: `Verify_that_{scenario_in_snake_case}`
