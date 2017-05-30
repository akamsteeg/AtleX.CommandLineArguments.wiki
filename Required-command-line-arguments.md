AtleX.CommmandLineArguments has the notion of optional and required arguments. By default, all arguments are optional. The user is not required to supply them and parsing and validation succeeds when they're omitted from the command line.

Required arguments however, are just like the name suggests: Required. The user must specify them otherwise validation will fail and the result of `CommandLineArguments.TryParse()` will be false.

To mark an argument as required, decorate the property in the `Arguments` class with a `[Required]` attribute:

```csharp
internal sealed class CliArguments : Arguments
{
    [Required]
    public string Name
    {
        get;
        set;
    }
}
```