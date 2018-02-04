### CS-Script
**Dependency:**<br/> 
&nbsp;&nbsp;&nbsp;&nbsp;CS-Script.bin <br/>

**Content:**<br/> 
&nbsp;&nbsp;&nbsp;&nbsp;Scripting.native.cs<br/>
&nbsp;&nbsp;&nbsp;&nbsp;Scripting.evaluator.cs<br/>
&nbsp;&nbsp;&nbsp;&nbsp;Scripting.Extensions.cs<br/>


----

### CS-Script.bin
**Dependency:**<br/> 
&nbsp;&nbsp;&nbsp;&nbsp;Microsoft.CodeAnalysis.CSharp.Scripting<br/>

**Content:**<br/> 
&nbsp;&nbsp;&nbsp;&nbsp;CSScriptLibrary.dll<br/>
&nbsp;&nbsp;&nbsp;&nbsp;Mono.CSharp.dll<br/>

----

### CS-Script.RoslynProvider
**Dependency:**<br/> 
&nbsp;&nbsp;&nbsp;&nbsp;CS-Script.bin<br/>
&nbsp;&nbsp;&nbsp;&nbsp;Microsoft.Net.Compilers<br/>

**Content:**<br/> 
&nbsp;&nbsp;&nbsp;&nbsp;CSSRoslynProvider.dll<br/>
&nbsp;&nbsp;&nbsp;&nbsp;Scripting.native.Roslyn.cs<br/>

----

### CS-Script.lib
**Dependency:**<br/> 
&nbsp;&nbsp;&nbsp;&nbsp;none<br/>

**Content:**<br/> 
&nbsp;&nbsp;&nbsp;&nbsp;CSScriptLibrary.dll<br/>

----

### CS-Script.lib.Roslyn
**Dependency:**<br/> 
&nbsp;&nbsp;&nbsp;&nbsp;Microsoft.CodeAnalysis.CSharp.Scripting<br/>
&nbsp;&nbsp;&nbsp;&nbsp;CS-Script.lib<br/>

**Content:**<br/> 
&nbsp;&nbsp;&nbsp;&nbsp;none<br/>

----

### CS-Script.Core
**Dependency:**<br/> 
&nbsp;&nbsp;&nbsp;&nbsp;System.Runtime.Loader<br/>
&nbsp;&nbsp;&nbsp;&nbsp;Microsoft.CodeAnalysis.Scripting.Common<br/>
&nbsp;&nbsp;&nbsp;&nbsp;Microsoft.CodeAnalysis.CSharp.Scripting<br/>
&nbsp;&nbsp;&nbsp;&nbsp;Microsoft.Extensions.DependencyModel<br/> 

**Content:**<br/> 
&nbsp;&nbsp;&nbsp;&nbsp;CSScriprLib.dll<br/>



