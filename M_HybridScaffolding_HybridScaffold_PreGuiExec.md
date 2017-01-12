# HybridScaffold.PreGuiExec Method 
 

Runs pre Gui Execution, also allows for manipuation of the forms as needed.

**Namespace:**&nbsp;<a href="N_HybridScaffolding">HybridScaffolding</a><br />**Assembly:**&nbsp;HybridScaffolding (in HybridScaffolding.dll) Version: 1.0.2.0 (1.0.2.0)

## Syntax

**C#**<br />
``` C#
public virtual Form PreGuiExec(
	Form mainForm
)
```

**VB**<br />
``` VB
Public Overridable Function PreGuiExec ( 
	mainForm As Form
) As Form
```

**C++**<br />
``` C++
public:
virtual Form^ PreGuiExec(
	Form^ mainForm
)
```

**F#**<br />
``` F#
abstract PreGuiExec : 
        mainForm : Form -> Form 
override PreGuiExec : 
        mainForm : Form -> Form 
```


#### Parameters
&nbsp;<dl><dt>mainForm</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/w4bcxb43" target="_blank">System.Windows.Forms.Form</a><br />The form to display.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/w4bcxb43" target="_blank">Form</a><br />Returns the Form passed.

## See Also


#### Reference
<a href="T_HybridScaffolding_HybridScaffold">HybridScaffold Class</a><br /><a href="N_HybridScaffolding">HybridScaffolding Namespace</a><br />