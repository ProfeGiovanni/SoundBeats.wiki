Si ud cuenta con una base de datos instalada en su sistema y requiere mapear las tablas a su modelo de entidades, siga estos pasos.

Entity Framework utiliza el método scaffold para mapear las tablas alojadas en una base de datos a clases de su proyecto de C#. Para este ejemplo, se utiliza una base de datos llamada Sakila, alojada en MySQL. Se empleará Mysql EF Core para realizar el mapeo. 

1. Ubíquese en la carpeta raíz de su proyecto destino.

2. Para hacer efectivo el scaffolding, por cuestiones de la versión 3.1 de NetCore, se deberá instalar estos dos paquetes en el proyecto Core:

```console
dotnet add src\SoundBeats.Core\SoundBeats.Core.csproj package MySql.Data.EntityFrameworkCore
dotnet add src\SoundBeats.Core\SoundBeats.Core.csproj package Microsoft.EntityFrameworkCore.Design --version 3.1.10
``` 

2. La siguiente sentencia establece la creación del DbContext en el proyecto destino, la creación de las entidades dentro de la solución y agrega la cadena de conexión en un método de la clase DbContext; ejecútela desde la carpeta del proyecto _**Infrastructure**_:

```console
dotnet ef dbcontext scaffold "database=iotdashboard;server=localhost;port=3306;user id=root;password=mysqlserver" MySql.Data.EntityFrameworkCore -o ../SoundBeats.Core/Domain -c SoundBeatsDbContext --context-dir ../SoundBeats.Infrastructure/Data --context-namespace SoundBeats.Infrastructure.Data  -s ../SoundBeats.Core/SoundBeats.Core.csproj -v
```
Atributo | Descripción
--- | ---
-s src/SoundBeats.Core/SoundBeats.Core.csproj | Ruta relativa al folder del proyecto de inicio
-o ../SoundBeats.Core/Domain | Ruta relativa al folder de destino de las entidades.
-c SoundBeatsDbContext | La clase de **DbContext** para usar. Si se usa múltiples clases de contexto, esta opción es requerida.
--context-dir ../SoundBeats.Infrastructure/Data | Directorio donde se alojará la clase DbContext 
--context-namespace | SoundBeats.Infrastructure.Data

## **ADVERTENCIA**
Una vez haya terminado el proceso de Scaffold desde EF, deberá hacer unos cambios en los archivos generados.

1. Los archivos de entidades serán creados bajo el namespace "**SounBeats.Core.Domain**" así como el archivo de clase del _**DbContext**_; en este deberá cambiar el namespace a:

**[SoundBeatsDbContext.cs]**
```cs
namespace SounBeats.Infrastructure.Data
```

2. En la misma clase, diríjase al método _**OnConfiguring **_para comentar el código que está dentro de este método; le aparecerá una línea similar a la siguiente y coméntela (no la requerimos):

```cs 
if (!optionsBuilder.IsConfigured)
{
    optionsBuilder.UseMySQL("database=iotdashboard;server=localhost;port=3306;user id=root;password=mysqlserver");
}
```

3. Vaya a la clase _**StartUp.cs**_ del proyecto **Web **y agregue en el método _**ConfigureServices**_ el llamado a la cadena de conexión que se ha establecido en el archivo _**appsettings.json**_
```cs
services.AddDbContext<SoundBeatsDbContext>(options =>
                options.UseMySQL(Configuration.GetConnectionString("SoundBeatsConnection")));
```

y agregue los correspondientes namespace en la sección using:
```cs
using SoundBeats.Infrastructure.Data;
using Microsoft.EntityFrameworkCore;
```
4. Verifique en su proyecto Web la creación de un controlador basado en EF con vistas.