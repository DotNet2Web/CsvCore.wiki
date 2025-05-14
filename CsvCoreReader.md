The `CsvCoreReader` lets you read CSV files using a strongly typed approach, supports header mapping, custom delimiters, and data validation.

## Registering the Service

```csharp
builder.Services.AddScoped<ICsvCoreReader, CsvCoreReader>();
```

## Basic Usage

Here’s how to use the reader in your service:

```csharp
public class Foo(ICsvCoreReader csvCoreReader)
{
    public void ReadWithHeaderAndCustomDelimiter()
    {
        var results = csvCoreReader
            .UseDelimiter(';')
            .Read<ResultModel>(Path.Combine("AnyPath", "YourFile.csv"));
    }
}
```



## Validation Support

Enable validation using `.Validate()`:

```csharp
var result = csvCoreReader
    .Validate()
    .Read<ResultModel>(Path.Combine("AnyPath", "YourFile.csv"));
```

Invalid rows will be logged into an `*_errors.csv` file. You can customize the location:

```csharp
csvCoreReader.SetErrorPath(@"C:\Temp\Errors");
```

## Pre-checking Validity

```csharp
var result = csvCoreReader
    .IsValid<ResultModel>(Path.Combine("AnyPath", "YourFile.csv"));
```

This returns a list of validation errors with row number, property, and message.
