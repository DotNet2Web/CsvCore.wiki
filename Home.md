# CsvCore the only csv Handling Package you'll ever need

Welcome to the documentation for the `CsvCoreReader` and `CsvCoreWriter` utilities provided by DotNet2Web.

This library offer a simple yet powerful way to work with CSV files in .NET applications. With minimal setup, you can read and write CSV files using strongly typed models, support culture-specific delimiters, and even validate input data.

### Components

- [CsvCoreReader](./CsvCoreReader)
- [CsvCoreWriter](./CsvCoreWriter)

### Quick Setup

To install, register the components with your IoC container:

```csharp
builder.Services.AddScoped<ICsvCoreReader, CsvCoreReader>();
builder.Services.AddScoped<ICsvCoreWriter, CsvCoreWriter>();
