# How to Rebuild ExcelSpanUtility Executable

## Project Overview
**ExcelSpanUtility** is a Windows desktop application that allows you to span Excel windows across multiple monitors.

- **Technology**: C# .NET 8.0 WPF Application
- **Platform**: Windows 10 or higher
- **Requirements**: .NET 8.0 SDK

---

## Prerequisites

### 1. Install .NET 8.0 SDK (Required)

**Option A: Direct Download**
1. Go to: https://dotnet.microsoft.com/download/dotnet/8.0
2. Download **".NET 8.0 SDK"** (NOT Runtime) for Windows x64
3. Run the installer
4. Restart your computer

**Option B: Using winget (Windows 11/10)**
```cmd
winget install Microsoft.DotNet.SDK.8
```

**Verify Installation:**
```cmd
dotnet --version
```
You should see: `8.0.x`

---

## How to Rebuild the Executable

### Method 1: Using Batch Files (Easiest)

Navigate to the `ExcelSpanUtility` folder and double-click one of these files:

**Recommended:**
- **`COMPILAR.bat`** - Full clean build with dependency download
- **`COMPILAR_SIMPLE.bat`** - Simple build (faster if dependencies exist)

**Alternative Options:**
- **`CompileAndRun.bat`** - Compile and optionally run
- **`COMPILAR_FINAL.bat`** - Production build
- **`PublishSelfContained.bat`** - Create standalone executable

### Method 2: Using Command Line

Open Command Prompt or PowerShell in the project directory:

```cmd
cd ExcelSpanUtility\ExcelSpanUtility

# Clean previous builds
dotnet clean

# Restore dependencies
dotnet restore

# Build the application
dotnet build --configuration Release
```

### Method 3: Using Visual Studio
1. Open `ExcelSpanUtility.sln` in Visual Studio
2. Select **Release** configuration
3. Build > Build Solution (or press Ctrl+Shift+B)

---

## Where to Find the Executable

After successful compilation, the executable will be located at:

```
ExcelSpanUtility\ExcelSpanUtility\bin\Release\net8.0-windows\ExcelSpanUtility.exe
```

---

## Build Output Information

The project is configured with:
- **Target Framework**: .NET 8.0 Windows
- **Output Type**: Windows Executable (WinExe)
- **Self-Contained**: Yes (includes .NET runtime)
- **Platform**: Windows x64
- **Single File**: Yes (when published)

---

## Running the Application

### Option 1: Direct Execution
Double-click the executable:
```
bin\Release\net8.0-windows\ExcelSpanUtility.exe
```

### Option 2: Using Batch File
Double-click: **`EJECUTAR_DIRECTO.bat`**

### Option 3: Using dotnet run
```cmd
cd ExcelSpanUtility\ExcelSpanUtility
dotnet run
```

---

## Troubleshooting

### Error: "dotnet is not recognized"
- Install .NET 8.0 SDK (see Prerequisites)
- Close and reopen your terminal after installation
- Verify: `dotnet --version`

### Error: Build Failed
1. Delete `bin` and `obj` folders
2. Run: `dotnet restore`
3. Run: `dotnet build --configuration Release`

### Alternative: Use Troubleshooting Batch Files
- **`ARREGLAR_DEPENDENCIAS.bat`** - Fix dependency issues
- **`RESET_PROYECTO_SIMPLE.bat`** - Reset project to clean state
- **`COMPROBAR_PROYECTO.bat`** - Check project status
- **`VER_ERRORES.bat`** - View build errors

### Application Doesn't Detect Excel
- Ensure Excel is open with at least one file
- Run as Administrator (Right-click > Run as administrator)

---

## Quick Start Guide

1. **First Time Setup:**
   ```
   Double-click: COMPILAR.bat
   Wait 1-2 minutes for compilation
   ```

2. **Using the Application:**
   - Open Excel with a file
   - Run `EJECUTAR_DIRECTO.bat` or the executable
   - Click "Refresh" to detect Excel windows
   - Select an Excel window from the list
   - Select target monitors (Ctrl+Click for multiple)
   - Click "Span Selected Monitors"

---

## Notes

- You only need to compile once
- After first compilation, just run the executable
- Requires Excel to be installed and running
- Requires 2 or more monitors for span functionality
- Windows 10 or higher required
- Compatible with Office 2013 or newer

---

## Project Structure

```
ExcelSpanUtility/
├── ExcelSpanUtility/
│   ├── bin/Release/net8.0-windows/  ← EXECUTABLE HERE
│   ├── MainWindow.xaml              ← UI Definition
│   ├── MainWindow.xaml.cs           ← Main Logic
│   ├── Services/                    ← Core Services
│   │   ├── ExcelWindowService.cs
│   │   ├── MonitorService.cs
│   │   └── ...
│   ├── ExcelSpanUtility.csproj      ← Project Configuration
│   └── *.bat                        ← Build Scripts
```

---

## Additional Resources

- **Simple Instructions**: See `LEEME_PRIMERO.txt`
- **Detailed Instructions**: See `INSTALL_INSTRUCTIONS.md`
- **Portable .NET**: See `USE_PORTABLE_DOTNET.md`

---

*Last Updated: 2025-11-04*
