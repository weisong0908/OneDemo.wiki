# Objectives
This project demonstrates using the new ASP.NET Core Razor Pages to build a website. Similar to MVC, the pages are rendered at server-side but instead of a MVC architecture, Razor pages work like the old WebForm.

# Getting Started
1. Create a new ASP.NET Core Razor Page project by running the following command:
```bash
dotnet new webapp
```
2. To use EntityFramework, install the following packages:
```bash
dotnet add package Microsoft.EntityFrameworkCore.SQLite
dotnet add package Microsoft.EntityFrameworkCore.Design
```
3. To use the scaffolding, install the following packages:
```bash
dotnet add package Microsoft.EntityFrameworkCore.SqlServer
dotnet add package Microsoft.VisualStudio.Web.CodeGeneration.Design
```
and the following dotnet tool:
```bash
dotnet tool install --global dotnet-aspnet-codegenerator
```

# Creating Razor Pages with Scaffolding
1. Prepare the model class (a POCO class)
2. Prepare the DbContext
3. Run the following command:
```bash
dotnet aspnet-codegenerator razorpage -m <NameOfModel> -dc <NameOfDbContext> -udl -outDir Pages\<NameOfPage> --referenceScriptLibraries
```
*Note: the command `--referenceScriptLibraries` adds `_ValidationScriptsPartial` to Edit and Create pages*