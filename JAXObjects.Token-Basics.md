JAXBase uses the JAXObjects class to create VFP like variable support where the variable can hold any data type including objects, following closely with how VFP variables work.<br>

### JAXObjects.SimpleToken
The JAXObjects.SimpleToken holds the value given and stores it as an object.  The properties for SimpleToken are as follows:<br>

Property | Data Type | Initial Value | Description
 -- |  -- |  -- |  -- | --
_setAsType | | | |
_value | | | |
Dec | | | |
DefaultValue | | | |
HasChanged | | | |
PropertyName | | | |
PropertyType | | | |
PropertyProtection | | | |
ReadOnly | | | |
Type | | | |

Method | Parameters | Returns | Description
 -- |  -- |  -- |  --
IsNull | | | 
MakeNull | | | 
SetAsType | | | 
SetDefaultValue | | | 
SetDefaultValue | | | 
SetToDefault | | | 
SetWithSimpleToken | | | 
Value | | | 
ValueAsBool | | | 
ValueAsDateOnly | | | 
ValueAsDateTime | | | 
ValueAsDouble | | | 
ValueAsEmpty | | | 
ValueAsInt | | | 
ValueAsLong | | | 
ValueAsString | | | 

<br><br>

### JAXObjects.Token
JAXObjects.Token is the wrapper that allows you to create a variable, array, or class property.  When a Token is created, the default value is false.<br>
Here is some example code demonstrating how to use it.<br><br>


// Create a token and set initial value to numeric 1, add
// 2 and then return as a double value, float, decimal and integer
JAXObject.Token tk1=new(1);
tk1.Element.Value=tk1.AsDouble() + 2D;
Console.WriteLine(tk1.AsDouble(), tk1.AsFloat(), tk1.AsDecimal(), tk1.AsInt());

// Now make it a date value and add 1 day
tk1.Element.Value = DateOnly.Now;
tk1.Element.Value = tk1.Element.Value +1;

// Now make it a datetime value and add 1 second
tk1.Element.Value = DateTime.Now;
tk1.Element.Value = tk1.Element.Value +1;

// Set token up as a 10 element 1D array
// true indicates to force the change if it's not already an array
tk1.SetDimension(0,10,true);

// Now set the first three array elements
// with different data types
tk1.SetElement(0,1);
tk1.Element.Value=1;

tk1.SetElement(0,2);
tk1.SetElement.Value="A"

tk1.SetElement(0,3);
tk1.SetElement.Value=DateTime.Now;

// Copy the tk1 array to tk2
JAXObjects.Token tk2=new();
tk2.CopyFrom(tk1);

// Now make tk3 a reference to tk2 so that
// if a change occurs in either, both will
// see the change.
JAXObjects.Token tk3=new();
tk3=tk2;


// Here we're going to set up a variable dictionary
JAXObjects vars=new();

// Set up aTemp as an array
vars.SetDimension("aTemp",2,10,true);

JAXObjects.Token myVal=1;

// Set up uTemp as a simple variable
// that will accept any data type
vars.SetToken("uTemp", myVal)

// Display TType - S=simple variable, A=Array
Console.WriteLine(vars.GetVar("uTemp").TType);  // Displays S
Console.WriteLine(vars.GetVar("aTemp").TType);  // Displays T

// Show variable type (typically C/D/L/N/O/T)
Console.WriteLine(vars.GetVar("uTemp").Element.Type);  // Displays N

// Nulls - The cleanest way is as follows
JAXObjects.Token nullTest=new();  // Now a logical value
nullTest.Element.SetNull();  // Now null

if (nullTest.Element.IsNull())
    Console.WriteLine("it's a null");

// Objects - In JAXBase, all objects are of type JAXObjectWrapper with no exceptions
// The AppClass which is used to pass information around in the system and is required 
// for creating a JAXObjectWrapper object.  In this case, App = an instance of AppClass
JAXObjectWrapper jow = new(App,"form")

// Now assign it to uTemp
vars.SetVar("uTemp",jow,1,1);  // 1,1 is used when it's a simple variable






