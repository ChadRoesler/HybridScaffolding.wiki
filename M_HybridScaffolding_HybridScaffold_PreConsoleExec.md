# HybridScaffold.PreConsoleExec Method 
 

Runs pre Console Execution, also allows for manipulation of the arguments as needed.

**Namespace:**&nbsp;<a href="N_HybridScaffolding">HybridScaffolding</a><br />**Assembly:**&nbsp;HybridScaffolding (in HybridScaffolding.dll) Version: 1.0.2.0 (1.0.2.0)

## Syntax

**C#**<br />
``` C#
public virtual string[] PreConsoleExec(
	string[] arguments
)
```

**VB**<br />
``` VB
Public Overridable Function PreConsoleExec ( 
	arguments As String()
) As String()
```

**C++**<br />
``` C++
public:
virtual array<String^>^ PreConsoleExec(
	array<String^>^ arguments
)
```

**F#**<br />
``` F#
abstract PreConsoleExec : 
        arguments : string[] -> string[] 
override PreConsoleExec : 
        arguments : string[] -> string[] 
```


#### Parameters
&nbsp;<dl><dt>arguments</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a>[]<br />The console arguments.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>[]<br />Returns the console arguments passed.

## See Also


#### Reference
<a href="T_HybridScaffolding_HybridScaffold">HybridScaffold Class</a><br /><a href="N_HybridScaffolding">HybridScaffolding Namespace</a><br />