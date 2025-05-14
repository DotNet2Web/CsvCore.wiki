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

## Mapping with the Header attribute position

Sometimes, in my experience always, you'll receive a csv were the column order does not match the order in your result model.
For those situations we created the `[Header]` attribute. 

When the columns in your csv don't match the model's order, use the `[Header(position)]`:

Example: `Set the column index on the correct property`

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

## Mapping with the Header attribute position and different column names

It can happen that you receive a csv file were the column names in the header record are different then the property names in your model.
This is were the `header` attribute will come to the rescue again.

When the column names in your csv don't match the model's property names, use the `[Header(position, name)]`:

Example: `Set the column name on the correct property`

_csv_
```
First_Name;Family_Name;Date_Of_Birth;Contact_Email
Foo;Bar;01/01/2025;foo@bar.com
```

_csharp_
```
public class PersonCustomNames
{
    [Header(1, "First_Name")]
    public string Name { get; set; }

    [Header(2, "Family_Name")]
    public string Surname { get; set; }

    [Header(3, "Date_Of_Birth")]
    public DateOnly BirthDate { get; set; }

    [Header(4, "Contact_Email")]
    public string Email { get; set; }
}
```