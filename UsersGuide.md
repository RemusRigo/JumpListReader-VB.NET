# Jump List Reader: User's Guide



## Downloads & Runtimes

Download the latest release from the [Releases page](https://github.com/RemusRigo/JumpListReader-VB.NET/releases).

Each release contains one folder per framework and architecture:

|Folder|Target Framework|Architecture|Required Runtime|
|-|-|-|-|
|`net8.0 x64`|.NET 8.0|64-bit|[.NET 8.0 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/8.0)|
|`net8.0 x86`|.NET 8.0|32-bit|[.NET 8.0 Desktop Runtime (x86)](https://dotnet.microsoft.com/download/dotnet/8.0)|
|`net10.0 x64`|.NET 10.0|64-bit|[.NET 10.0 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/10.0)|
|`net10.0 x86`|.NET 10.0|32-bit|[.NET 10.0 Desktop Runtime (x86)](https://dotnet.microsoft.com/download/dotnet/10.0)|

> **Which one do I need?** On 64-bit Windows 10/11, use **x64**. Pick the .NET version whose
> **Desktop Runtime** you already have installed, or install one from the links above.
> The plain ".NET Runtime" is not enough; Jump List Reader needs the **Desktop** Runtime.

To check which runtimes are installed, open a command prompt and run `dotnet --list-runtimes`
and look for a `Microsoft.WindowsDesktop.App 8.x` or `10.x` line.



## Install

Jump List Reader is portable: there is no installer.

1. Download and extract the folder that matches your system (see the table above), e.g. `net8.0 x64`.
2. Copy the **whole folder** to a location where you have write access, for example `D:\My Apps\Jump List Reader\`.
   The folder must contain all 5 files: `Jump List Reader.exe`, `Jump List Reader.dll`, `Jump List Reader.deps.json`,
   `Jump List Reader.runtimeconfig.json`, `OpenMcdf.dll`.
3. Double-click `Jump List Reader.exe`.

> If Windows blocks the file ("Windows protected your PC"), right-click `Jump List Reader.exe` →
> **Properties** → check **Unblock** → **OK**, then try again.



## What are Jump Lists?

Jump Lists are the lists of recent files and tasks you see when you right-click a program on the taskbar or in the Start menu.
Windows keeps them per user in:

|Type|Folder|
|-|-|
|**Automatic Destinations**|`%AppData%\Microsoft\Windows\Recent\AutomaticDestinations` (recent files, filled by Windows)|
|**Custom Destinations**|`%AppData%\Microsoft\Windows\Recent\CustomDestinations` (tasks and lists defined by the program)|

Each file is named after the **AppID** of the program, e.g. `5f7b5f1e01b83767.automaticDestinations-ms`.



## Usage

1. Both folders of the current user are filled in. To read another folder, click its browse button.
2. Check **Automatic Destinations** and/or **Custom Destinations**.
3. Click **Scan**. The upper list shows the Jump List files, grouped by type:

   |Column|Description|
   |-|-|
   |**File Name**|The Jump List file|
   |**App ID**|The program the Jump List belongs to (when the AppID is known)|
   |**Size**, **Modified**|File size and last change|

4. Click a file: the lower list shows its entries:

   |Column|Description|
   |-|-|
   |**#**|Entry number|
   |**Path**|The opened file or folder|
   |**Arg**|Command-line arguments|
   |**Description**|Description of the shortcut|
   |**Last Access Time**|When the entry was last used|

Select one or more files and press **Ctrl+C** to copy them to the clipboard (tab separated, ready to paste in Excel).
Right-click the title bar → **About...** for version information.

When a file can't be read, the error is written to `Logs\<year>\<month>\<day>\Jump List Reader.log`.



## Uninstall

Delete the folder you copied in step 2 of *Install*.
