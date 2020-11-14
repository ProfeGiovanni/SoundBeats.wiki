Si ud cuenta con una base de datos instalada en su sistema y requiere mapear las tablas a su modelo de entidades, siga estos pasos.

Entity Framework utiliza el método scaffold para mapear las tablas alojadas en una base de datos a clases de su proyecto de C#. Para este ejemplo, se utiliza una base de datos llamada Sakila, alojada en MySQL. Se empleará Mysql EF Core para realizar el mapeo. 

1. Ubíquese en la carpeta raíz de su proyecto destino.

2. La siguiente sentencia establece:

```console
dotnet ef dbcontext scaffold "database=Sakila;server=localhost;port=3306;user id=root;password=mysqlserver" MySql.Data.EntityFrameworkCore -s src/SoundBeats.Web/SoundBeats.Web.csproj -o ../SoundBeats.Core/Domain -c SoundBeatsDbContext --context-dir ../SoundBeats.Infrastructure -v

```
Atributo | Descripción
--- | ---
-s src/SoundBeats.Web/SoundBeats.Web.csproj | Ruta relativa al folder del proyecto de inicio
-o ../SoundBeats.Core/Domain | Ruta relativa al folder de destino de las entidades.
-c SoundBeatsDbContext | La clase de **DbContext** para usar. Si se usa múltiples clases de contexto, esta opción es requerida.
--context-dir ../SoundBeats.Infrastructure/Data | Directorio donde se alojará la clase DbContext 