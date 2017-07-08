## Deployment

As many other tools CS-Script provides an intensive command line interface that can be used from shell/terminal (e.g. Bash, PowerShell, command-prompt). This interface is particularly useful fo environments like Linux, where working from terminal is a predominate development approach.

CS-Script deployment model exist in two distinctive distribution forms:
* __*Simple*__<br> 
Applicable for Windows, Linux, Mac. Basically it is an XCopy approach when yuo can bring on the target system CS-Script binaries that you need. Typically it is the script engine executable (_cscs.exe_). While you may also want to bring _CSSRoslynProvider.dll_ along but strictly speaking _cscs.exe_ is all you need ro run C#  scripts.

* __*Complete*__<br> 
Applicable for Windows only. This model involves much dipper integration with the host OS. It involves bringing the software package (7z archive) from [GitHub Releases folder](https://github.com/oleg-shilo/cs-script/releases) unpacking it and launching the config console (_css_config.exe_), which performs all necessary configuration steps. Alternatively you can perform a single step deployment via the [Chocolatey CS-Script package](https://chocolatey.org/packages/cs-script). The _Complete_ deployment/distro contains much more than CS-Script binaries (_Simple_ distro). It also includes extra utilities and binaries targeting various rintimes and the documentation.
   <details>
  <summary>Full distro content (click to expand)</summary>
  &nbsp;&nbsp;- Integration with OS: system path, envars, shell-extensions, default editor association<br>  
  &nbsp;&nbsp;- GUI configuration console<br> 
  &nbsp;&nbsp;- NuGet and Wsdl third-party tools<br>
  &nbsp;&nbsp;- Collection of utility scripts<br>
  &nbsp;&nbsp;- Binaries targeting legacy runtimes (e.g. .NET 3.5)<br>
  &nbsp;&nbsp;- Complete set of Roslyn binaries<br>
  &nbsp;&nbsp;- Intensive _Samples_ library<br> 
  &nbsp;&nbsp;- Documentation<br> 
</details><br>


While _Complete_ distro contains many useful resources the _Simple_ one is what you would need in 90% of the cases. The script engine CLI is designed in such a way that it (single executable) can produce the minimal set of CS-Script documentation, samples and required configuration. The _Simple_ distro is applicable for all OSs and as such it is perfect as a basic environment for a crash-course in CS-Script.

----
## Quick Start

_Note, if you are running CS-Script on Mono you will always need to supply the `mono` prefix for all commands: `mono cscs.exe -ver` instead of `cscs -ver`. However this contains all samples written in the short form for teh sake of simplicity._ 

_**Create and execute sample script**_

  * `cscs -s` - prints sample script.
  * `cscs -s > sample.cs` - redirects sample script content into _sample.cs_ file 
  * `cscs sample.cs` - execute _sample.cs_ file 

  ![](res/sample.gif)

__*Hints and tips*__

- You can print the list of all supported commands with `cscs -cmd`
- You can access help for a specific command by typing `?` after the command (e.g. `cscs -syntax -?`)
- You can print the whole overview of CS-Script specific C# directives with `cscs -syntax`

- The most common/useful CS-Script directives for C# scripts are:
  - `//css_ref *` - [reference assembly](http://www.csscript.net/help/using_.net_assemblies.html)
  - `//css_inc *` - [include/import another script](http://www.csscript.net/help/Importing_scripts.html)
  - `//css_nuget *` - [reference nuget package](http://www.csscript.net/help/script_nugets.html)

----

## Command Line Interface
_Note, this section does not cover the whole CLI but only highlights its most important elements. The whole CLI documentation can be generated with `cscs -?` command. You can also access its latest copy [here](https://github.com/oleg-shilo/cs-script/blob/master/help.txt)._ 

----

Command: _**version**_

Syntax: `cscs -ver` (or just `cscs`)

Description: Prints full information about the current CS-Script environment.

![](res/ver.gif)

----

Command: _**commands**_ 

Syntax: `cscs -cmd` 

Description: Prints list of supported commands (arguments).

Syntax: `cscs -cmd ?` 

Description: Prints description of an individual command.

![](res/cmd.gif)

----




----
_Under development_


  