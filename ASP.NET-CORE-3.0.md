on Startup.cs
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