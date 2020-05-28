# Usage with .Net Framework 4.7+ and MVC 5

## Install Packages

Install the following packages:

- Kull.GenericBackend
- Unity.Mvc

The should create a UnityMvcActivator.cs and a UnityConfig.cs in the App_Start directory.

## UnityConfig.cs

You only have to place code in UnityConfig.cs usually. It should contains something like this:

```c#
using Kull.DatabaseMetadata;
using Kull.GenericBackend;
using Kull.MvcCompat;
using Newtonsoft.Json.Serialization;
using System.Data.Common;
using Unity;


 public class UnityConfig
    {
        public static UnityContainer Container { get; } = new UnityContainer();

        public static void RegisterServices()
        {
            Container.AddMvcCompat();
            Container.AddKullDatabaseMetadata();
            Container.AddGenericBackend()
                .ConfigureMiddleware(m =>
                {
                    // In MVC 5 it usually was common to use PascalCase. DefaultNamingStrategy just leaves everything as is
                    m.NamingStrategy = new DefaultNamingStrategy();
                })
                .AddSystemParameters()
                .AddFileSupport();
            Container.AddTransient<DbConnection>((sp) =>
            {
                return Kull.Data.DatabaseUtils.GetConnectionFromConfig("the config name");
            });
        }
    }
	
```

## backendconfig.json

You have to use the backendconfig.json file for the config, as there is no appsettings.json in MVC 5