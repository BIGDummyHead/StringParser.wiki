The handler is the main part of this library that can gather all [Commands](https://github.com/BIGDummyHead/StringParser/wiki/Attributes#command-attribute)
inside of a [ICommandModule](https://github.com/BIGDummyHead/StringParser/wiki/Interfaces#icommandmodule) and use your objects and strings to invoke those commands (methods).

So, here is how we can do it!

## Command Module Registration

> Boiler plate code to allow for simple registration

```csharp

class Example : ICommandModule
{
     public Example() {} //the ctor MUST be EMPTY for registration to complete!
 
     public ValueTask OnCommandExecute(MethodInfo method, object instance, object[] invokes, object? returnInstance)
     {
          throw new NotImplementedException(); //do not use this code.
     }

     [Command] //this will set the command.name to 'Ex'
     //or:
     //[Command("customName")] 
     void Ex(int a) //we can also make these 'async Task<T>'
     {
         //output:
         Console.WriteLine(a);
     }
     
     [Ignore] //we can tell the handler to ignore this method from being collected.
     [Command] //even with this applied the ignore attribute rules over.
     void Ex2(int a)
     {}
}
```


```csharp

Handler handler = new(); //optionally place in a config

//the type must inherit ICommandModule as show above
handler.RegisterModule<Example>();
//or:
//handler.RegisterModule(typeof(Example)); 
```

> Removing a module

```csharp

handler.UnRegisterModule<Example>();
//or: 
//handler.UnRegisterModule(typeof(Example));


