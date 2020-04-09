This project is striving for "self-documenting" code. To aid with this endeavor, a number of conventions are recommended (and enforced):

**Github:**
* Please don't work of the master branch, make your own branch instead
* For branches, use the naming convention: "contributor/feature"

**Naming:**

* Use camelCasing for member variables, local variables, and parameters
* Use PascalCasing for functions and class names
* Use CAPS_WITH_UNDERSCORES for consts and macros
* Use global before global variable names: globalMyVariable

**General:**

* Please keep complicated Object-Oriented features to a minimum! (Things like virtual functions, function overloading, tons of inheritance, etc.) They are almost always unnecessary, and usually make the code harder to read/understand, and slower to compile and execute
* Avoid abbreviations whenever you can stand it. It's definitely annoying to type stuff out all of the time, but it makes things more clear/readable for others
* Use spacing to indicate intended grouping when you can. For example, 36/2 + 5 shows that the 36/2 part happens first. In this example, it's obvious what would happen first, but it brings clarity in complicated scenarios. And if you typed something like 3 * 6+5 that lets others know that you probably intended something besides what you wrote (it's missing parentheses around the addition)
* Use spaces in general when you can as well, as it helps the reader parse what is going on. So:
```csharp
Function(input1, xy, someValue);
```
vs
```csharp
Function(input1,xy,someValue);
```
* For additional readability (and potentially better compiler optimizations), pull out complicated expressions into smaller sub-expressions. It's often better to write:
```csharp
int subValue = value1*value2 + 15;
int Value = subValue + (10/3);
```
instead of:
```csharp
int Value = (value1*value2 + 15) + (10/3);
```
* Please make variables public if they might be useful to tweak within Unity's inspector

**Style:**

* Don't put spaces when using keywords that use parens: 
```csharp
if(something), return(result);, etc.
```
* Open braces should always be at the beginning of the line after the statement that begins the block. Contents of the brace should be indented by 1 tab or 4 spaces. ALWAYS USE BRACES. THIS IS NOT OPTIONAL. See example below:
```csharp
if(someExpression)
{
    DoSomething();
}
else
{
    DoSomethingElse();
}
```
* “case” statements should be indented from the switch statement, and should always use braces:
```csharp
switch(someExpression) 
{
    case 0:
    {
        DoSomething();
    } break;
 
    case 1:
    {
        DoSomethingElse();
    } break;
 
    case 2: 
    {
        int n = 1;
        DoAnotherThing(n);
    } break;
}
```

**Labeling:**

* Try to label groups of code with comment summaries
* Comment unclear code, unfinished things, and the purposes of functions or various scopes. And mark off sections of code:
```csharp
// Label ///////////////////////////////////////// 
```