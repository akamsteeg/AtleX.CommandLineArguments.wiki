# Introduction

AtleX.CommandLineArguments features a rich and easy to use configuration system with which you can control its behaviour.

# Creating a configuration

There are two ways of configuring Atlex.CommandLineArguments. The first is to create a strongly typed configuration by extending `CommandLineArgumentsConfiguration`. This is especially useful for organisations that wish to standardise their configuration, since they can wrap it up in a NuGet package and use that throughout the organisation.

```csharp
public class MyConfiguration : CommandLineArgumentsConfiguration
  {
    public MyConfiguration()
    {
      this.HelpWriter = new WindowsStyleHelpWriter();
      this.Parser = new WindowsStyleCommandLineArgumentsParser();

      this.Validators.Add(new RequiredArgumentValidator());

      this.TypeParsers.Add(new BoolTypeParser());
      this.TypeParsers.Add(new StringTypeParser());
    }
  }
```

The second one is by using the fluent API `ConfigurationBuilder`:

```csharp
var configuration = ConfigurationBuilder.For(new WindowsStyleCommandLineArgumentsParser())
          .With(new WindowsStyleHelpWriter())
          .With(new RequiredArgumentValidator())
          .With(new BoolTypeParser())
          .With(new ByteTypeParser())
          .With(new CharTypeParser())
          .With(new DateTimeTypeParser())
          .With(new DecimalTypeParser())
          .With(new DoubleTypeParser())
          .With(new FloatTypeParser())
          .With(new IntTypeParser())
          .With(new LongTypeParser())
          .With(new ShortTypeParser())
          .With(new StringTypeParser());
```

# Using the configuration

Once the configuration is created you must assign is to `CommandLineArguments.Configuration` before calling `CommandLineArguments.TryParse()`.

```csharp
CommandLineArguments.Configuration = new MyConfiguration; // or assign the result of the ConfigurationBuilder
if (!CommandLineArguments.TryParse(args, out MyArguments arguments))
{
}
```