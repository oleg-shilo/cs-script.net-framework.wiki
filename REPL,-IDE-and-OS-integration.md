## OS integration, IDE and REPL

Interactive environments are essential part of any software development platform. Majority of scripting scripting solutions come with a simple REPL included. While more complex richer IDEs are usually developed by third-parties.

> _A simple [third-party REPL](http://www.codeproject.com/Articles/10212/CSI-A-Simple-C-Interpreter) is included into CS-Script_ _ExtensionPack_ _(cs-script/lib/tools/CSI). However it is rather not as comprehensive as similar products available from other vendors (e.g. Mono)._ 

Instead of developing its own REPL CS-Script makes a strong emphasis on a dedicated rich IDE. The choice of IDE instead or REPL is a recognition of the fact that the complexity of the production level scripting is by far higher then the use-case of REPL (rather 'educational' ny nature) and an industry standard IDE is a more appropriate choice. 

When developing a stand alone scripts you have two IDEs to choose from:

<u>**Visual Studio**</u>

CS-Script integration with Visual studio comes in two forms. 

_Shell extensions_ 

If you have CS-Script installed (e.g. with Chocolatey) you can just open any script file in visual Studio with CS-Script specific shell context menu:

![image](http://download-codeplex.sec.s-msft.com/Download?ProjectName=csscriptsource&DownloadId=1546543) 

The script file will not be just loaded in VS but the appropriate project infrastructure will be created on the fly. Thus you will be able to take advantage of the full power of VS and edit, execute and debug your script as any other C# code.

_Visual Studio 'CS-Script Tools' extension_

This extension deliveres the same experience as provided by shell extensions but without leaving Visual Sudio.
See [Visual Studio Gallery page](https://visualstudiogallery.msdn.microsoft.com/e457e0bb-e89c-4775-8350-bce4ed533148) for more details. 

<u>**Notepad++**</u>

While arguably nothing can compete with the power of Visual Studio in many cases the 'peoples editor' Notepad++ is a more attractive and practical alternative. 

CS-Script products family include a powerful '[CS-Script (Intellisense)](http://csscriptnpp.codeplex.com/)' Notepad++ plugin. While editing (with true Intellisence), executing and even debugging the scripts you can also benefit from lightning fast nature and rich functionality of Notepad++. 

The plugin also offers an interesting deployment opportunities. It includes a copy of the CS-Script engine thus the only thing you need to work with CS-Script C# scripts on any Windows with .NET (v4.0{"+"}) installed is a copy of Notepad++ with this plugin enabled. The plugin also allows you to package yours scripts so they can be brought and executed on other systems without the need for CS-Script to be installed.

The plugin home page contains plenty details about the product but to put it simple "the plugin brings true VS experiences in Notepad". 

<u>_Project support_</u>:

![image](http://download-codeplex.sec.s-msft.com/Download?ProjectName=csscriptnpp&DownloadId=817096)

<u>_Intellisense_</u>:

![image](http://csscript.net/npp/css_npp.gif)