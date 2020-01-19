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

on the Startup.cs
``` C#
  // This method gets called by the runtime. Use this method to add services to the container.
  public void ConfigureServices(IServiceCollection services)
  {
      services.AddSingleton<IXmlResovle>(s =>
      {
          var resovle = new XmlResovle();
          resovle.Load("./Mappers", "*.xml");
          return resovle;
      });

      services.AddScoped(s =>
      {
          var logger = s.GetService<ILogger<SqlDbContext>>();
          var resovle = s.GetService<IXmlResovle>();
          return new SqlDbContext(new DbContextBuilder()
          {
              Connection = new MySqlConnection(Configuration.GetConnectionString("mysql")),
              DbContextType = DbContextType.Mysql,
              XmlResovle = resovle,
          }, logger);
      });
      services.AddControllers();
  }

```

create the file stuent.xml
``` xml
<?xml version="1.0" encoding="utf-8" ?>
<commands namespace="student">
 <!--
   define variables
 -->
  <variable id="columns">
    Id,Age,Name
  </variable>

  <variable id="offset">
    ORDER BY (SELECT 1) OFFSET @Index ROWS FETCH NEXT @Count ROWS ONLY
  </variable>

  <!--
      access variable:${id}
  -->
  <select id="list">
    select ${columns} from student
    <where>
      <if test="Age!=null" value="Age>@Age"/>
    </where>
    LIMIT @Index,@Count
  </select>

  <insert id="add">
    insert into student(name,age)values(@Name,@age)
  </insert>

</commands>
```
create the file SqlBatisController.cs

``` C#
[ApiController]
[Route("[controller]")]
public class SqlBatisController : ControllerBase
{
    private readonly IXmlResovle _resovle;
    private readonly SqlDbContext _context;
    public SqlBatisController(IXmlResovle resovle, SqlDbContext context)
    {
        _resovle = resovle;
        _context = context;
       
    }

    [HttpGet]
    public IActionResult QueryList()
    {
        _context.Open();
        var p = new 
        { 
            Age = (int?)3,
            Index = 1,
            Count = 10 
        };
        var data = _context.From("student.list", p)
            .ExecuteQuery<Student>();
        return Ok(data);
    }
    
    //return sql
    [HttpGet]
    public IActionResult GetCommand()
    {
        var sql = _resovle.Resolve("student.add");
        return Ok(sql);
    }

}

```