

# UNDER CONSTRUCTION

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

5. A la clase IdentityContext, renombre el namespace a:
```cs
SoundBeats.Infrastructure.Identity
```

6. Resuelva las dependencias rotas de la sigiuente manera, desde la carpeta de "SoundBeats.Infrastructure", installe los paquetes:

```console
dotnet add package Microsoft.AspNetCore.Identity --version 2.2.0

dotnet add package Microsoft.AspNetCore.Identity.EntityFrameworkCore --version 3.1.10
```

7.Reemplace el método OnModelCreating() con el siguiente código:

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


