# What is Reflection?

Reflection is needed when you want to **_inspect contents of an assembly_**. For example look at your Visual Studio editor
intellisense, when you type “.” (dot) before any object, it gives you all the members of the object. This is possible because of Reflection.

Reflection also goes one step further; it can also invoke a member which is inspected. For instance if Reflection detects that there is a
method called GetChanges in an object, we can get a reference to that method instance and invoke it on runtime.
In simple words Reflection passes through two steps: “Inspect” and “Invoke” (optional). The "Invoke" process is optional.

![image](https://github.com/roshanamb/Documents/assets/11040128/41c8e26b-fe87-425d-b295-e481a129bb12)

# Implement Reflection

Implementing reflection in c# is a two step process , 1st get the “type” of the object and then use the type to browse members like
“methods” , “properties” etc.

**Step 1:** Get the type of the object. So for example you have a DLL ClassLibrary1.dll which has a class called Class1. We can use the **Assembly** (belongs to the **System.Reflection** namespace) class to get a reference to the type of the object.
Later we can use **Activator.CreateInstance** to create an instance of the class. The **GetType()** function helps us to get a reference to the type of the object.
>     var myAssembly = Assembly.LoadFile(@"C:\ClassLibrary1.dll");
>     var myType = myAssembly.GetType("ClassLibrary1.Class1");
>     dynamic objMyClass = Activator.CreateInstance(myType);
>     // Get the class type
>     Type parameterType = objMyClass.GetType();
Step 2: Once we have a reference of the type of the object we can then call **GetMembers or GetProperties **to browse through the methods and properties of the class.
>     // Browse through members
>     foreach (MemberInfo objMemberInfo in parameterType.GetMembers())
>     {Console.WriteLine(objMemberInfo.Name);}
>     // Browse through properties.
>     foreach (PropertyInfo objPropertyInfo in parameterType.GetProperties())
>     {Console.WriteLine(objPropertyInfo.Name);}
In case you want to invoke the member which you have inspected, you can use InvokeMember to **invoke** the method. Below is the code:
>     parameterType.InvokeMember("Display",BindingFlags.Public| BindingFlags.NonPublic| 
>        BindingFlags.InvokeMethod| BindingFlags.Instance,null, objMyClass, null);

# Practical uses of Reflection

* If you are creating an application like a Visual Studio editor where you want to show the internals of an object by using intellisense.
* If you are creating a unit testing framework. In unit testing frameworks we need to invoke methods and properties dynamically for testing purpose.
* Sometimes we would like to dump properties, methods, and assembly references to a file or show it on screen.

# Dynamic Keyword

What if you are not sure of the type of value you want to store in a variable? This is where dynamic programming is plays a vital role. Dynamic programming is supported by the dynamic keyword that was introduced in C# 4.0. 

The dynamic keyword is used to declare dynamic types. The dynamic types tell the compiler that the object is defined as dynamic and skip type-checking at compiler time; delay type-checking until runtime. All syntaxes are checked and errors are thrown at runtime. The dynamic programming was introduced to provide a cross reference between .NET and non .NET APIs such as COM APIs, IronPython, and the COM version of the HTML Document Object Model (DOM).

>     // Before the introduction of dynamic.
>     Application excelApplication = new Application();
>     ((Excel.Range)excelApp.Cells[1, 1]).Value2 = "Name";
>     Excel.Range range2008 = (Excel.Range)excelApp.Cells[1, 1];

>     // After the introduction of dynamic, the access to the Value property and
>     // the conversion to Excel.Range are handled by the run-time COM binder.
>     dynamic excelApp = new Application();
>     excelApp.Cells[1, 1].Value = "Name";
>     Excel.Range range2010 = excelApp.Cells[1, 1];

![image](https://github.com/roshanamb/Documents/assets/11040128/8c911730-f745-414b-9998-e0c60fb4a534)

# Difference between Reflection and dynamic

* Both Reflection and dynamic are used when we want to operate on an object during runtime.
* The first and foremost difference is that using dynamic is very simple, less code, and easily understandable as compared with the reflection.
* Reflection is used to inspect the meta-data of an object. It also has the ability to invoke members of an object at runtime.
* dynamic evaluates object calls at runtime. So compiler is least bothered if those methods / properties exist or not.
* dynamic uses Reflection internally. It caches the method calls made thus improving performance to a certain extent.
* Reflection can invoke both public and private members of an object while dynamic can only invoke public members.
* dynamic is instance specific: you don't have access to static members; you have to use Reflection in those scenarios.
* So, the biggest difference between dynamic and reflection is that if you are talking about inspecting metadata, then you should use Reflection. But if you are invoking the methods, properties, fields, etc, of an object, then you need to use the dynamic keyword in C#.
![image](https://github.com/roshanamb/Documents/assets/11040128/bbc636ff-3e9a-4a29-a0d0-bec09671d2db)




