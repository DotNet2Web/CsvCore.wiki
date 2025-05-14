## Model Mapping

In the most ideal world the content of the csv file will match the target model. 
If that is the case simply create a class (model) that will match the csv content.

Example: `Result model that matches the csv content`

_csv_
```
Name;Surname;Birthdate;Email
Foo;Bar;01/01/2025;foo@bar.com
```

_csharp_
```
public class ResultModel
{
    public string Name { get; set; }
    public string Surname { get; set; }
    public string Birthdate { get; set; }
    public string Email { get; set; }
}
```

## Custom Mapping with the Header Attribute

Sometimes, in my experience always, you'll receive a csv were the column order does not match the order in your result model.
For those situations we created the `[Header]` attribute. 

When the columns in your csv don't match the model's order, use the `[Header(position)]`:

Example: 'Set the column index on the correct property'

_csv_
```
Surname;Name;Birthdate;Email
Bar;Foo;01/01/2025;foo@bar.com
```

_csharp_
```
public class NotMatchingPersonModel
{
    [Header(2)]
    public string Name { get; set; }

    [Header(1)]
    public string Surname { get; set; }

    [Header(3)]
    public DateOnly BirthDate { get; set; }

    [Header(4)]
    public string Email { get; set; }
}
```