# CsvCoreWriter

The `CsvCoreWriter` allows you to write lists of models into CSV files using custom delimiters, header overrides, and optional header rows.

## Registering the Service

```csharp
builder.Services.AddScoped<ICsvCoreWriter, CsvCoreWriter>();
```

## Writing CSV Files

Define a model:

```csharp
public class PersonModel
{
    public string Name { get; set; }
    public string Surname { get; set; }
    public string Birthdate { get; set; }
    public string Email { get; set; }
}
```

Example usage:

```csharp
var records = new List<PersonModel>
{
    new()
    {
        Name = "Foo",
        Surname = "Bar",
        BirthDate = new DateOnly(2025, 04, 16),
        Email = "foo@bar.nl"
    }
};

csvCoreWriter.Write(Path.Combine("AnyPath", "YourFile.csv"), records);
```

## Customizing Output

Use a custom delimiter and remove the header:

```csharp
csvCoreWriter
    .UseDelimiter(';')
    .WithoutHeader()
    .Write<ResultModel>(Path.Combine("AnyLocation", "YourFile.csv"), records);
```

## Header Attributes for Custom Column Names

```csharp
public class NotMatchingPersonModel
{
    [Header(1, "First_Name")]
    public string Name { get; set; }

    [Header(2, "Family Name")]
    public string Surname { get; set; }

    [Header(3, "DateOfBirth")]
    public DateOnly BirthDate { get; set; }

    [Header(4, "Contact Email")]
    public string Email { get; set; }
}
```

This will write headers like:
```
First_Name;Family Name;DateOfBirth;Contact Email
```

Simple and elegant!
