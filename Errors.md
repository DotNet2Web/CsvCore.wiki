## Basic usage

When using the `Validate()` method on the reader and if there are any errors in the csv file.

The reader then will create a file called `<originalfilename>_errors.csv`.

The filename will be the same as the original file, but we just add `_errors.csv` to it.

By default the errors file will be written at the location were your application is run.

## SetErrorPath

If you want to store the error file on a different location you have to use the `SetErrorPath` method on the reader and provide a path.

Calling the `.SetErrorPath()` without a path it still writes the error file to the same location as the application is run.

Example: `Error file will be written in the same location as the application is run`

_csharp_
```
   var result = csvCoreReader
        .Validate()
        .SetErrorPath()
        .Read<ResultModel>(Path.Combine("AnyPath", "YourFile.csv"));

```

If you need those error files to be written somewhere else provide a path to the `.SetErrorPath("AnyPath")` method on the reader

Example: `Set the error path to another path`

_csharp_
```
    var result = csvCoreReader
        .SetErrorPath(@"C:\Temp\Errors")
        .Validate()
        .Read<ResultModel>(Path.Combine("AnyPath", "YourFile.csv"));
```

The errors file contains the following information:

1. Rownumber, the number of the row the error occurred. If there are more errors on the same row you will get a line per error in the file.
2. Property, the property that we could not parse the data to.
3. ConversionError, we will try to explain why we could not parse your data.