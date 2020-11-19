ASP .NETCore no permite actualizar los cambios realizados sobre las vistas de forma inicial a como se hacía en ASP .NET Framework. Para ello, realice lo siguiente:

1. Agregue desde NuGet Package Manager el siguiente Nuget

```console
Microsoft.AspNetCore.Mvc.Razor.RuntimeCompilation (versión 3.1.10)
```

2. Modifique la línea que aparece como "services.AddControllersWithViews();" en el método _**ConfigureServices**_ en la clase _**Starup.cs**_ del proyecto Web.

```cs 
services.AddControllersWithViews().AddRazorRuntimeCompilation(); ;
```

