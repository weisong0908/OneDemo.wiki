# Objectives
This project demonstrates using Sentry SDK to integrate with ASp.NET Core for logging

# Getting Started
1. Within the created ASP.NET Core WebAPI project, add the following package:
```bash
dotnet add package Sentry.AspNetCore
```
2. Insert `UseSentry` as soon as possible at the `Program.cs`:
```c#
public static IHostBuilder CreateHostBuilder(string[] args) =>
    Host.CreateDefaultBuilder(args)
        .ConfigureWebHostDefaults(webBuilder =>
        {
            webBuilder.UseSentry().UseStartup<Startup>();
        });
```
3. Add the following configurations to `appsettings.json`:
```json
"Sentry": {
    "Dsn": "<obtain from sentry project>",
    "IncludeRequestPayload": true,
    "SendDefaultPii": true,
    "MinimumBreadcrumbLevel": "Debug",
    "MinimumEventLevel": "Warning",
    "AttachStackTrace": true,
    "Debug": true,
    "DiagnosticsLevel": "Error"
  }
```

# Using Sentry
After the simple set up, there isn't anything else to do. Sentry will log when:
1. Uncaught exception is thrown, or
2. `ILogger.Log<LogLevel>()` is used for manual logging (Note: in the sample, "Warning" is set to be the `MinimumEventLevel ` or minimum log level, so any of the methods `LogWarning()`, `LogError()`, and `LogCritical()` will work.
