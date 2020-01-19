Deserializer
``` C#
var deserializer = TypeConvert.GetDeserializer(typeof(Student));
 
Dictionary<string,object> keyvalues = deserializer(new Student
{
    Id = 10,
    Age = 10,
    IsDelete = true,
    Name = "zs"
});

```

Serializer
``` C#
var cmd = db.Connection.CreateCommand();
cmd.CommandText= "select * from Student";
var reader = cmd.ExecuteReader();
var serializer = TypeConvert.GetSerializer<Student>(new TypeMapper(),reader);
while (reader.Read())
{
    Student student = serializer(reader);
}
```