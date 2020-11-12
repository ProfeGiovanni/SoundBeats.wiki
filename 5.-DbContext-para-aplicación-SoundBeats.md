## Adición en Proyecto SoundBeats.Web

1. Abra el archivo appsettings.json del proyecto _**SoundBeats.Web**_ y agregue el siguiente código en la línea 2

```javascript
  "ConnectionStrings": {
    "SoundBeatsConnection": "Server=localhost;Port=3306;Database=soundbeats;Uid=root;Pwd=mysqlserver;"
  },
```

***


## Adición en Proyecto SoundBeats.Infrastructure

1. Cree una carpeta llamada "Data" dentro del proyecto _**SoundBeats.Infrastructure**_.

2. En la carpeta Data, cree una clase que llamará **SoundBeatsDbContext**.

3. Reemplace el contenido de la clase con el siguiente código:

```cs
using Microsoft.EntityFrameworkCore;
using SoundBeats.Core.Domain;

namespace SoundBeats.Infrastructure.Data
{
    public class SoundBeatsDbContext : DbContext
    {
        public SoundBeatsDbContext(DbContextOptions<SoundBeatsDbContext> options) : base(options)
        {

        }

        public DbSet<Country> Countries { get; set; }
        public DbSet<Artist> Artists { get; set; }
    }
}
```

***


## Adición en Proyecto SoundBeats.Web

4. Abra el archivo **Startup.cs** del proyecto _**SoundBeats.Web**_ y en el método **ConfigureServices**, agregue la sigiuente línea:

```cs
services.AddDbContext<SoundBeatsDbContext>(options =>
                options.UseMySQL(Configuration.GetConnectionString("SoundBeatsConnection")));
```
y agregue la siguiente línea al final de la sección de usings:

```cs 
using SoundBeats.Infrastructure.Data;
using Microsoft.EntityFrameworkCore;
``` 

