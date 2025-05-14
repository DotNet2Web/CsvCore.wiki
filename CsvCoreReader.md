The `CsvCoreReader` lets you read CSV files using a strongly typed approach, supports header mapping, custom delimiters, and data validation.

## Basic usage

The most basic use of the reader is to use constructor injection, use the field to call the Read method with a model to add your csv data.
When calling the `.Read<Model>(fullpathtoyourcsvfile)`, we will read the csv file for you and convert all lines into records of your specified type.

By default we wont validate your data, see the validation chapter in this wiki.

**A little note:**
- _If you have a non-nullable dateonly / datetime property in your model, and the csv file contains a null value, the reader will set these properties to their MinValues._

The result of the Read method is an IEnumerable of your type. 

Example: `just plain reading the csv file`

_csv_
```text
Name;Surname;Birthdate;Email
Foo;Bar;01/01/2025;foo@bar.com
```

_csharp_
```
// A model that matches the data.
public class ResultModel
{
    public string Name { get; set; }

    public string Surname { get; set; }

    public string Birthdate { get; set; }

    public string Email { get; set; }
}
```

_csharp_
```
public class Foo(ICsvCoreReader csvCoreReader)
{
    public void Read()
    {
         var results = csvCoreReader.Read<ResultModel>(Path.Combine("AnyPath", "YourFile.csv")); 
    }    
}
```

## Without a header
When you receive a CSV file without a header record, we need to know about this. Otherwise we will convert the first record into an object and that is something you dont want :)

Example: `Reading without a header record`

_csv_
```
Foo;Bar;01/01/2025;foo@bar.com
```

_csharp_
```
public void ReadWithoutHeaderRecordAndCustomDelimiter()
{
    var results = csvCoreReader
         .WithoutHeader()
         .Read<ResultModel>(Path.Combine("AnyPath", "YourFile.csv")); 
}
```