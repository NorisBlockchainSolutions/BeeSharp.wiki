In case of Errors or unforseen behaviour, BeeSharp provides a number of info providers, as well as own exceptions to describe the current situation and help developers to handle problems.

# Exceptions

BeeSharp's own exceptions can be found in Root > Exceptions.

# Debug Information Providers

BeeSharp has a number of providers that provide additional information for debugging.

They are located in Root > DebugInfoProvider and contain an event with additional debug information, that is thrown in case the provides scenario occurs.

Let's say, for instance, that a developer want's to know about all types that are requested from directors during json serialization that are not known to BeeSharp.

```
public void UnregisteredTypeRequestedHandler(object sender, UnregisteredTypeEventArgs e)
{
    Console.WriteLine($"Unregistered type at {e.Director}: {e.Message}!");
}

public static void Main(string[] args)
{
    DirectorInfoProvider.UnregisteredTypeRequested += UnregisteredTypeRequestedHandler;
}
```

This code first creates an EventHandler UnregisteredTypeRequestedHandler, that logs all occurrences of unregistered type request on any director on console. In Main we then add the EventHandler to the UnregisteredTypeRequested-Event, so it is called on every occurrence.