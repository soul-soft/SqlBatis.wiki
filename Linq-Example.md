create the file Student.cs

``` C#
public class Student
{
    public int? Id { get; set; }
    public string Name { get; set; }
    public int? Age { get; set; }
    public bool? IsDelete { get; set; }
}
```

create the file Func.cs

``` C#
[Function]
public static class Func
{
    public static T COUNT<T>(T column) => default;
    public static string GROUP_CONCAT<T>(T column) => default;
    public static string CONCAT(params object[] columns) => default;
    public static string REPLACE(string column, string oldstr, string newstr) => default;
}
```

create the file SqlDbContext.cs

``` C#
public class SqlDbContext : DbContext
{
    private static readonly IXmlResovle resovle;
    static SqlDbContext()
    {
        resovle = new XmlResovle();
        resovle.Load(@"E:\SqlBatis\SqlBatis.Test", "*.xml");          
    }
    public IDbQuery<Student> Students { get => new DbQuery<Student>(this); }

    protected override void OnLogging(string message, IDataParameterCollection parameter = null, int? commandTimeout = null, CommandType? commandType = null)
    {
        Debug.WriteLine($"============================{DateTime.Now}================================");
        Debug.WriteLine(message);
        if (parameter!=null)
        {
            foreach (IDataParameter item in parameter)
            {
                Debug.WriteLine($"{item.ParameterName}={item.Value}");
            }
        }
        Debug.WriteLine("==============================================================================");
    }
    protected override DbContextBuilder OnConfiguring(DbContextBuilder builder)
    {
        builder.Connection = new SqlConnection("Data Source=192.168.31.33;Initial Catalog=test;User ID=sa;Password=yangche!1234;Pooling=true");
        builder.XmlResovle = resovle;
        builder.DbContextType = DbContextType.SqlServer;
        return builder;
    }
}

``` 
examples

``` C#
//insert
var row = db.Students
    .Filter(a => a.Id)
    .Insert(new Student()
    {
        Name = "zs"
    });
var id = db.Students
    .Filter(a => a.Id)
    .InsertReturnId(new Student()
    {
        Name = "zs"
    });
//update
var row = db.Students
    .Filter(a => a.Id)
    .Where(a => a.Id == 1)
    .Update(new Student()
    {
        Age = 90,
        IsDelete = false,
        Name = "zs"
    });
row = db.Students
   .Set(a => a.IsDelete, true)
   .Set(a => a.Age, a => a.Age + 1)
   .Where(a => a.Id == 3)
   .Update();
//delete
var row = db.Students
     .Where(a => a.Id == 1)
     .Delete();
//count
var count = db.Students
     .Where(a => a.Age > 3)
     .Count();
//exists
var flag1 = db.Students
     .Where(a => a.Age > 3)
     .Exists();

var flag2 = db.Students
    .Where(a => a.Age < 3)
    .Exists();
//dynamic query
var p = new { Id = (int?)1, Age = (int?)2 };

var list = db.Students
     .Where(a => a.Id == p.Id, p.Id != null)
     .Where(a => a.Age == p.Age, p.Age != null)
     .Select();
//group
var list = db.Students
    .GroupBy(a => a.Age)
    .Select(s => new
    {
        s.Age,
        Id = Func.COUNT(1)
    });
//skip
var list1 = db.Students
     .Skip(1, 10)
     .Select();

var list2 = db.Students
   .Take(10)
   .Select();
//page
var list1 = db.Students
    .Page(1, 2)
    .SelectMany();

var list2 = db.Students
   .OrderBy(a => new { a.Id, a.IsDelete })
   .Page(2, 2)
   .SelectMany();
//operator
var arr = new int?[] { 1, 2, 3 };

var list1 = db.Students
    .Where(a => Operator.In(a.Id, arr))
    .Select().ToList();
var list2 = db.Students
    .Where(a => Operator.Contains(a.Name, "zs"))
    .Select().ToList();
var list3 = db.Students
    .Where(a => a.IsDelete == true)
    .Select().ToList();

```
