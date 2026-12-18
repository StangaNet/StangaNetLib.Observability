# StangaNetLib.Observability

[![.NET CI](https://github.com/StangaNet/StangaNetLib.Observability/actions/workflows/main.yml/badge.svg)](https://github.com/StangaNet/StangaNetLib.Observability/actions/workflows/main.yml)
![NuGet](https://img.shields.io/badge/nuget-2.0.0-blue)
![.NET](https://img.shields.io/badge/.NET-10.0%20%7C%2011.0-512BD4)

ASP.NET Core observability middleware: correlation IDs, structured request logging, global exception handling (RFC 7807 ProblemDetails), ETag conditional requests, security headers, and PII log masking. Integrates with [`StangaNetLib.Core`](https://github.com/StangaNet/StangaNetLib.Core) (`Result`, `Guard`, `DomainException`).

## Design Philosophy

- **Domain-centric**: correlation, masking, and middleware as capabilities.
- **Functional failures**: PII masking returns `Result<T>` from Core.
- **Defensive programming**: `Guard.Against` for input validation.
- **Modern .NET**: `net10.0` / `net11.0` with OpenTelemetry-friendly correlation.

## Installation

The package is hosted on **GitHub Packages** (pulls Core from the same feed).

```xml
<!-- NuGet.config — source key must match your packageSourceCredentials -->
<configuration>
  <packageSources>
    <add key="StangaNet" value="https://nuget.pkg.github.com/StangaNet/index.json" />
  </packageSources>
</configuration>
```

```xml
<!-- .csproj -->
<PackageReference Include="StangaNetLib.Observability" Version="2.0.0" />
```

## Supported frameworks

| Package version | Target frameworks | Status |
|---|---|---|
| 2.x | `net10.0`, `net11.0` | Active |
| 1.x (last: 1.1.1) | `net8.0`, `net9.0`, `net10.0` | Deprecated — no further updates, including security fixes |

.NET 8 and .NET 9 reached end of support on November 10, 2026. Projects that still target them can keep using `StangaNetLib.Observability` 1.1.1; every new release targets .NET 10 and .NET 11 only.

See [CHANGELOG.md](./CHANGELOG.md) for release history.

## How it's built

The 1.x line of this library was written by hand. From 2.0.0, it is developed together with several AI models (cloud-hosted and locally-run), and every change is reviewed by the maintainer before a release.

The 2.x line is an experimental environment: Semantic Versioning is respected, but the library is not guaranteed for critical production use. See [AI in StangaNet development](https://github.com/StangaNet/.github/blob/main/AI.md).

## Core Components

| Namespace | Components | Purpose |
|---|---|---|
| `StangaNetLib.Observability.Middleware` | Correlation, logging, exceptions, ETag, security headers | HTTP pipeline |
| `StangaNetLib.Observability.Correlation` | `ICorrelationIdAccessor` | Per-request ID |
| `StangaNetLib.Observability.Masking` | `ILogMaskingService` | PII masking |
| `StangaNetLib.Observability.Options` | `ObservabilityOptions`, `SecurityHeadersOptions` | Configuration |
| `StangaNetLib.Observability.Extensions` | `AddStangaNetLibObservability`, `UseStangaNetLibObservability` | DI / pipeline |

## Project Structure

```
StangaNetLib.Observability/
├── assets/
│   └── package-icon.png
├── build/
│   └── StangaNetLib.Observability.props
├── src/
│   └── StangaNetLib.Observability/
│       ├── Attributes/
│       ├── Correlation/
│       ├── Extensions/
│       ├── Masking/
│       ├── Middleware/
│       └── Options/
└── tests/
    └── StangaNetLib.Observability.Tests/
```

## Quick Start

```csharp
builder.Services.AddStangaNetLibObservability();

var app = builder.Build();
app.UseStangaNetLibObservability();
```

## CI/CD

On push/PR to `main` and `workflow_dispatch`, the shared StangaNet workflow:

1. Restores, builds, and tests on .NET 10 and .NET 11
2. Packs the NuGet package (with symbols)
3. Publishes to GitHub Packages outside pull requests
4. Uploads the `.nupkg` as a build artifact
