JAXBase uses the JAXObjects class to create VFP like variable support where the variable can hold any data type including objects, following closely with how VFP variables work.<br>

### JAXObjects.SimpleToken
The JAXObjects.SimpleToken holds the value given and stores it as an object.<br>


### JAXObjects.Token
JAXObjects.Token is the wrapper that allows you to create a variable, array, or class property.  When a Token is created, the default value is false.<br>
Here is some example code demonstrating how to use it.<br><br>


// Create a token and set initial value to numeric 1, add<br>
// 2 and then return as a double value, float, decimal and integer<br>
JAXObject.Token tk1=new(1);<br>
tk1.Element.Value=tk1.AsDouble() + 2D;<br>
Console.WriteLine(tk1.AsDouble(), tk1.AsFloat(), tk1.AsDecimal(), tk1.AsInt());<br>
<br>
// Now make it a date value and add 1 day<br>
tk1.Element.Value = DateOnly.Now;<br>
tk1.Element.Value = tk1.Element.Value +1;<br>
<br>
// Now make it a datetime value and add 1 second<br>
tk1.Element.Value = DateTime.Now;<br>
tk1.Element.Value = tk1.Element.Value +1;<br>
<br>
// Set token up as a 10 element 1D array<br>
// true indicates to force the change if it's not already an array<br>
tk1.SetDimension(0,10,true);<br>
<br>
// Now set the first three array elements<br>
// with different data types<br>
tk1.SetElement(0,1);<br>
tk1.Element.Value=1;<br>
<br>
tk1.SetElement(0,2);<br>
tk1.SetElement.Value="A"<br>
<br>
tk1.SetElement(0,3);<br>
tk1.SetElement.Value=DateTime.Now;<br>
<br>
// Copy the tk1 array to tk2<br>
JAXObjects.Token tk2=new();<br>
tk2.CopyFrom(tk1);<br>
<br>
// Now make tk3 a reference to tk2 so that<br>
// if a change occurs in either, both will<br>
// see the change.<br>
JAXObjects.Token tk3=new();<br>
tk3=tk2;<br>
<br>
<br>
// Here we're going to set up a variable dictionary<br>
JAXObjects vars=new();<br>
<br>
// Set up aTemp as an array<br>
vars.SetDimension("aTemp",2,10,true);<br>
<br>
JAXObjects.Token myVal=1;<br>
<br>
// Set up uTemp as a simple variable<br>
// that will accept any data type<br>
vars.SetToken("uTemp", myVal)<br>
<br>
// Display TType - S=simple variable, A=Array<br>
Console.WriteLine(vars.GetVar("uTemp").TType);  // Displays S<br>
Console.WriteLine(vars.GetVar("aTemp").TType);  // Displays T<br>
<br>
// Show variable type (typically C/D/L/N/O/T)<br>
Console.WriteLine(vars.GetVar("uTemp").Element.Type);  // Displays N<br>
<br>
// Nulls - The cleanest way is as follows<br>
JAXObjects.Token nullTest=new();  // Now a logical value<br>
nullTest.Element.SetNull();  // Now null<br>
<br>
if (nullTest.Element.IsNull())<br>
    Console.WriteLine("it's a null");<br>
<br>
// Objects - In JAXBase, all objects are of type JAXObjectWrapper with no exceptions<br>
// The AppClass which is used to pass information around in the system and is required <br>
// for creating a JAXObjectWrapper object.  In this case, App = an instance of AppClass<br>
JAXObjectWrapper jow = new(App,"form")<br>
<br>
// Now assign it to uTemp<br>
vars.SetVar("uTemp",jow,1,1);  // 1,1 is used when it's a simple variable<br>






