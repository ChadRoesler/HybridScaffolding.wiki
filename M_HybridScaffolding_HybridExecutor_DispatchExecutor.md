# HybridExecutor.DispatchExecutor Method 
 

Determines the run type and executes the built scaffold appropriately.

**Namespace:**&nbsp;<a href="N_HybridScaffolding">HybridScaffolding</a><br />**Assembly:**&nbsp;HybridScaffolding (in HybridScaffolding.dll) Version: 1.0.2.0 (1.0.2.0)

## Syntax

**C#**<br />
``` C#
public static void DispatchExecutor(
	HybridScaffold scaffold,
	string[] arguments,
	Type mainFormType
)
```

**VB**<br />
``` VB
Public Shared Sub DispatchExecutor ( 
	scaffold As HybridScaffold,
	arguments As String(),
	mainFormType As Type
)
```

**C++**<br />
``` C++
public:
static void DispatchExecutor(
	HybridScaffold^ scaffold, 
	array<String^>^ arguments, 
	Type^ mainFormType
)
```

**F#**<br />
``` F#
static member DispatchExecutor : 
        scaffold : HybridScaffold * 
        arguments : string[] * 
        mainFormType : Type -> unit 

```


#### Parameters
&nbsp;<dl><dt>scaffold</dt><dd>Type: <a href="T_HybridScaffolding_HybridScaffold">HybridScaffolding.HybridScaffold</a><br />The scaffold built.</dd><dt>arguments</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a>[]<br />The console arguments.</dd><dt>mainFormType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />The form to display.</dd></dl>

## See Also


#### Reference
<a href="T_HybridScaffolding_HybridExecutor">HybridExecutor Class</a><br /><a href="N_HybridScaffolding">HybridScaffolding Namespace</a><br />