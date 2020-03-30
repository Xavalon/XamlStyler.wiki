The power of XAML Styler is also wrapped in a small executable that can be integrated into build scripts, git commit templates, and more. Xstyler.exe is built on top of the same styling engine that powers the Visual Studio plugin, and can be configured by specifying an [external configuration](https://github.com/Xavalon/XamlStyler/wiki/External-Configurations).

[![NuGet version](https://badge.fury.io/nu/XamlStyler.Console.svg)](https://badge.fury.io/nu/XamlStyler.Console) 

Standalone: [XamlStyler.Console-3.0.0.zip](https://github.com/Xavalon/XamlStyler/releases/download/3.0/XamlStyler.Console-3.0.0.zip)

#### Basic Usage
```sh
./xstyler.exe -f "MainPage.xaml" -c "Config.json"
```

```sh
./xstyler.exe -r -d "C:\Solution\" -c "Config.json"
```

#### Help
````sh
XAML Styler #.#.#.#
Copyright (c) Xavalon 2016

  -f, --file         XAML file to process (supports comma-separated list).

  -d, --directory    Directory to process XAML files in.

  -c, --config       JSON file containing XAML Styler settings configuration.

  -i, --ignore       (Default: False) Ignore XAML file type check and process
                     all files.

  -r, --recursive    (Default: False) Recursively process specified directory.

  -p, --passive      (Default: False) Check files follow proper formatting without
					 making any modifications.

  -l, --loglevel     (Default: Default) Levels in order of increasing detail:
                     None, Minimal, Default, Verbose, Debug

  --help             Display this help screen.
````

_Note: xstyler.exe cannot detect Visual Studio indentation options (see [Indent Size](https://github.com/Xavalon/XamlStyler/wiki/External-Configurations#indent-size) for more information)._

#### Examples
- [[PowerShell|PowerShell]] - Running xstyler.exe from Windows PowerShell.
- [[Command Prompt|Command Prompt]] - Running xstyler.exe from Windows Command Prompt.
- [[Batch File|Batch File]] - Batch process XAML files in your projects.
- [[Git Bash|Git Bash]] - Running xstyler.exe from Git Bash.
- [[Git Hook|Git Hook]] - Integrate with your commit process to ensure XAML files are formatted before getting checked in.

<sub>**Have a useful recipe?** *Let us know, and we will add it to the Wiki for others to use in their projects.*</sub>