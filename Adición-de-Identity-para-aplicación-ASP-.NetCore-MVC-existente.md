

# SCAFFOLD DE IDENTITY DESDE VISUAL STUDIO

Si su aplicación no implementa ASP Identity, realice las siguientes operaciones.

1. Desde el Explorador de Soluciones, haga clic derecho al proyecto "SounBeats.Web" > Agregar > Nuevo elemento con Scaffold...
2. En la zona izquierda del cuadro de diálogo, seleccione la opción Identidad > click en Agregar.
3. En el cuadro de diálogo de "Agregar Identidad", seleccione las opciones:
* Seleccione una página de plantilla (layout), ubicada en la carpeta /Views/Shared/; la plantilla predeterminada es _Layout.html
* Seleccione las opciones que quiere agregar, se sugieren las siguientes:

![Options](https://github.com/ProfeGiovanni/SoundBeats/blob/main/documentation/options.png)

* Seleccione el botón "+" para crear una nueva clase de contexto de datos (DbContext). Nómbrela como "Identity" en la selección que da el cuadro. Debe quedar algo como:
```
SoundBeats.Web.Data.IdentityContext
``` 
* Haga clic en el botón "agregar".


4. Para mantener el uso de los DbContext separados de capa de presentación, cree una carpeta en el proyecto Infrastructure, llamado Identity y corte y pegue el archivo "IdentityContext.cs" a esa carpeta.

5. A la clase _**IdentityContext**_, renombre el namespace a:
```cs
SoundBeats.Infrastructure.Identity
```

6. Resuelva las dependencias rotas de la sigiuente manera, desde la carpeta de "SoundBeats.Infrastructure", installe los paquetes:

```console
dotnet add package Microsoft.AspNetCore.Identity --version 2.2.0

dotnet add package Microsoft.AspNetCore.Identity.EntityFrameworkCore --version 3.1.10
```

7.Reemplace el método **OnModelCreating()** de la clase _**IdentityContext**_ con el siguiente código:

```cs 
protected override void OnModelCreating(ModelBuilder builder)
        {
            base.OnModelCreating(builder);
            // Customize the ASP.NET Identity model and override the defaults if needed.
            // For example, you can rename the ASP.NET Identity table names and more.
            // Add your customizations after calling base.OnModelCreating(builder);

            base.OnModelCreating(builder);

            builder.Entity<IdentityUser<string>>(entity =>
            {
                entity.Property(m => m.Id).HasMaxLength(127);
            });

            builder.Entity<IdentityRole>(entity => entity.Property(m => m.Id).HasMaxLength(127));
            builder.Entity<IdentityRole>(entity => entity.Property(m => m.ConcurrencyStamp).HasColumnType("varchar(256)"));

            builder.Entity<IdentityUserLogin<string>>(entity =>
            {
                entity.Property(m => m.LoginProvider).HasMaxLength(127);
                entity.Property(m => m.ProviderKey).HasMaxLength(127);
            });

            builder.Entity<IdentityUserRole<string>>(entity =>
            {
                entity.Property(m => m.UserId).HasMaxLength(127);
                entity.Property(m => m.RoleId).HasMaxLength(127);
            });

            builder.Entity<IdentityUserToken<string>>(entity =>
            {
                entity.Property(m => m.UserId).HasMaxLength(127);
                entity.Property(m => m.LoginProvider).HasMaxLength(127);
                entity.Property(m => m.Name).HasMaxLength(127);
            });
        }
```
Esto permitirá a Migrations crear las llaves primarias con los tamaños permitidos por MySQL.

8. El proceso de Scaffold para Identity crea una clase llamada "IdentityHostingStartup", resuelva las dependencias rotas:
```cs
using SoundBeats.Infrastructure.Identity;
```
Reemplace el uso de "options.UseSqlServer" por "options.UseMySQL". Deberá quedar la línea de agregar el nuevo DbContext de Identity similar a lo siguiente:

```cs
 services.AddDbContext<IdentityContext>(options =>
                    options.UseMySQL(
                        context.Configuration.GetConnectionString("IdentityContextConnection")));
```

Y elimine las dependencias no necesarias con <kbd>CTRL</kbd> <kbd>R</kbd> + <kbd>CTRL</kbd> <kbd>G</kbd>.

9. En el archivo "appsettings.json", se ha agregado una nueva cadena de conexión llamada "IdentityContextConnection"; reemplace el valor de dicha variable con la cadena de conexión de "SoundBeatsConnection". Deberá quedar algo similar a esto:

```js
"ConnectionStrings": {
    "SoundBeatsConnection": "Server=localhost;Port=3306;Database=iotdashboard;Uid=root;Pwd=mysqlserver;",
    "IdentityContextConnection": "Server=localhost;Port=3306;Database=iotdashboard;Uid=root;Pwd=mysqlserver;"
  },
```

# EJECUCIÓN DE MIGRATIONS

10. Aplique Migrations al nuevo DbContext (Identity) desde consola y en la carpeta de SoundBeats.Web:

```console
dotnet ef migrations add CreateIdentitySchema --context IdentityContext -p ../SoundBeats.Infrastructure/SoundBeats.Infrastructure.csproj -s SoundBeats.Web.csproj -o Identity/Migrations --verbose
```

11. Verifique que la solución compila correctamente y que no tenga ningún error con <kbd>CTRL</kbd> <kbd>SHIFT</kbd> <kbd>B</kbd>

12. Actualice la base de datos con: 
```console
dotnet ef database update -c IdentityContext -p ../SoundBeats.Infrastructure/SoundBeats.Infrastructure.csproj -s SoundBeats.Web.csproj --verbose
```

# MODIFICACIÓN DE LAYOUT PARA AGREGAR OPCIONES DE LOGIN

13. Abra el archivo "_Layout.cshtml" ubicado en la Carpeta /Shared del proyecto Web. Ubique la línea 

`<div class="navbar-collapse collapse d-sm-inline-flex flex-sm-row-reverse">` 

y en la siguiente línea agregue:

```html
<partial name="_LoginPartial" />
```

Deberá quedar algo similar a esto:

```html
<div class="navbar-collapse collapse d-sm-inline-flex flex-sm-row-reverse">
	<partial name="_LoginPartial" />
	<ul class="navbar-nav flex-grow-1">
		<li class="nav-item">
			<a class="nav-link text-dark" asp-area="" asp-controller="Home" asp-action="Index">Home</a>
		</li>
		<li class="nav-item">
			<a class="nav-link text-dark" asp-area="" asp-controller="Home" asp-action="Privacy">Privacy</a>
		</li>
		<li class="nav-item">
			<a class="nav-link text-dark" asp-area="" asp-controller="Home" asp-action="AboutMe">Sobre mí</a>
		</li>
	</ul>
</div>
```

