Csv files are based on a delimiter, normally you can depend on the system settings for the delimiter. 

## Basic Usage:

When the provided csv file delimiter matches the system delimiter simply call the read method on the reader.
CsvCore will determine what the system delimiter is and will use that for reading.

Example: `Using system Delimiter`

```csharp
public class Foo(ICsvCoreReader csvCoreReader)
{
    public void ReadUsingSystemDelimiter()
    {
        var results = csvCoreReader.Read<ResultModel>(Path.Combine("AnyPath", "YourFile.csv"));
    }
}
```

## Custom Usage:

When the csv file uses a delimiter other then the systems default, it is possible to tell the reader which delimiter to use by calling the `.UseDelimiter` method. 

Example: `Using a custom delimiter`

```csharp
public class Foo(ICsvCoreReader csvCoreReader)
{
    public void ReadWithCustomDelimiter()
    {
        var results = csvCoreReader
            .UseDelimiter(';')
            .Read<ResultModel>(Path.Combine("AnyPath", "YourFile.csv"));
    }
}
```

