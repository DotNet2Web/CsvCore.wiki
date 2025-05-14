By default `CsvCoreReader` wont validate your data. We read your data, add it to a list of your result model and we are done. 

Any validation with that result you can do it on your own, you know best what to do with it.

But if you want us to validate the data in the CSV file and only add success records to the list of result models you can. 

## Validation Support

Example: `Enable validation using .Validate()`

_csharp_
```
var result = csvCoreReader
    .Validate()
    .Read<ResultModel>(Path.Combine("AnyPath", "YourFile.csv"));
```

The result will only contain all valid rows from your csv file. 
Any invalid rows will be logged into an `*_errors.csv` file. 

## Pre-checking Validity

If you want to know if there are any errors, and if so what kind of errors, in the provided csv before actual reading the csv file. 

You can call the `.IsValid<ResultModel>()` method. 

This method will check the CSV file and tries to parse the data onto your supplied `ResultModel`. 
The result of the `.IsValid<ResultModel>()` is an `IEnumerable<ValidationModel>` containing:

1. Rownumber, the number of the row the error occurred. If there are more errors on the same row you will get a line per error in the file.
2. Property, the property that we could not parse the data to.
3. ConversionError, we will try to explain why we could not parse your data.

_csharp_
```
IEnumerable<ValidationModel> errors = csvCoreReader
    .IsValid<ResultModel>(Path.Combine("AnyPath", "YourFile.csv"));
```
