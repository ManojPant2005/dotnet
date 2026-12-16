# .NET CLI Learning – ProductService

A practical, command-by-command guide to learning the .NET CLI by building a Product Management REST API.

## Learning setup

- Project: `ProductService`
- Framework: .NET 10
- Shell: Windows PowerShell
- IDE: Visual Studio (VS Code can also be used)
- Approach: Run each command, understand its arguments, verify the result, and record useful notes.

> Important: Run commands from the folder indicated in each lesson. A command that works from a solution folder may not work from a project folder.

---

## Learning roadmap

| Phase | Topic | What we'll do |
|---|---|---|
| 01 | SDK and environment | Inspect installed SDKs, runtimes and CLI help |
| 02 | Project templates | Create the ProductService API |
| 03 | Solution management | Create and manage the `.sln` file |
| 04 | Project references | Connect API, Application and Infrastructure |
| 05 | Build and run | Build, run, clean and inspect projects |
| 06 | NuGet packages | Add, list, update and remove packages |
| 07 | Entity Framework Core | Install tools, create migrations and update database |
| 08 | Configuration | Work with environments and user secrets |
| 09 | Testing | Create and run test projects |
| 10 | Publishing | Publish the API for deployment |
| 11 | Advanced CLI | Explore useful diagnostic and maintenance commands |

---

# Phase 01 – SDK and environment

## 1. Check the installed .NET SDK

```powershell
dotnet --version
```

**Purpose:** Displays the active .NET SDK version.

**Example output:**

```text
10.0.403
```

The exact output depends on the SDK installed on your machine.

## 2. Display detailed .NET environment information

```powershell
dotnet --info
```

**Purpose:** Displays information about the installed SDK, runtimes, operating system, architecture and environment.

**When to use:** When checking a development machine or troubleshooting SDK-related issues.

## 3. List installed SDKs

```powershell
dotnet --list-sdks
```

**Purpose:** Lists all installed .NET SDK versions.

**Example output:**

```text
10.0.403 [C:\Program Files\dotnet\sdk]
```

## 4. List installed runtimes

```powershell
dotnet --list-runtimes
```

**Purpose:** Lists installed .NET runtimes.

**Remember:**
- SDK: Used to create, build, test and publish .NET applications.
- Runtime: Used to execute .NET applications.

## 5. Display general CLI help

```powershell
dotnet --help
```

**Purpose:** Displays available .NET CLI commands and general options.

## 6. Get help for a specific command

```powershell
dotnet new --help
dotnet build --help
dotnet run --help
dotnet publish --help
```

**Purpose:** Displays the available options and syntax for a particular command.

---

# Phase 02 – Project templates

We will create the ProductService API in this phase.

## 1. List available project templates

```powershell
dotnet new list
```

**Purpose:** Lists the project and item templates installed with the .NET SDK.

## 2. Search for a specific template

```powershell
dotnet new list webapi
```

**Purpose:** Filters the available templates to find the Web API template.

## 3. Create a Web API project

```powershell
dotnet new webapi -n ProductService.API
```

**Purpose:** Creates a new ASP.NET Core Web API project.

**Arguments:**
- `new`: Creates a project or file from a template.
- `webapi`: Selects the Web API template.
- `-n`: Specifies the project name.

## 4. Create a project in a specific directory

```powershell
dotnet new webapi -n ProductService.API -o src/ProductService.API
```

**Purpose:** Creates the project inside the specified output directory.

**Arguments:**
- `-o`: Specifies the output directory.

## 5. List options for a template

```powershell
dotnet new webapi --help
```

**Purpose:** Shows the options supported by the Web API template, such as authentication and OpenAPI-related settings.

> Template options can differ between SDK versions. Check the help output from your installed SDK before using an option.

---

# Practical exercise – Phase 01

Run these commands in PowerShell:

```powershell
dotnet --version
dotnet --info
dotnet --list-sdks
dotnet --list-runtimes
dotnet --help
dotnet new list
```

Record your observations:

- Installed SDK version:
- Installed runtime versions:
- Operating system:
- Web API template available: Yes / No

---

# Command reference

| Command | Purpose |
|---|---|
| `dotnet --version` | Display active SDK version |
| `dotnet --info` | Display detailed environment information |
| `dotnet --list-sdks` | List installed SDKs |
| `dotnet --list-runtimes` | List installed runtimes |
| `dotnet --help` | Display general CLI help |
| `dotnet new list` | List installed templates |
| `dotnet new webapi -n Name` | Create a Web API project |

---

## Learning rules

1. Do not just copy and paste commands. Understand each argument.
2. Execute commands yourself in PowerShell.
3. Check the generated files and folders after every project-creation command.
4. Keep this document updated as we progress.
5. Do not move to the next phase until the current practical exercise is complete.

**Next lesson:** Create the ProductService solution and add the API project to it.
