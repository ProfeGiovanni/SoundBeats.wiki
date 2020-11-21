1. Desde la consola, ingrese a la carpeta _SoundBeats.Infrastructure_

```console
cd src\SoundBeats.Infrastructure
````

2. Cuando deba actualizar su modelo de Entidades, ejecute migrations cambiándole el nombre de la migración; en el siguiente comando se ejecuta para una migración que se llamará "InitialModel", reemplace por el nuevo nombre y que indique algún cambio relevante a través del nombre:

```console
dotnet ef migrations add InitialModel --context SoundBeatsDbContext -p ../SoundBeats.Infrastructure/SoundBeats.Infrastructure.csproj -s SoundBeats.Web.csproj -o Data/Migrations --verbose
```  

3. Ejecute la actualización de base de datos con el comando _database update_.
```console
dotnet ef database update -c SoundBeatsDbContext -p ../SoundBeats.Infrastructure/SoundBeats.Infrastructure.csproj -s ../SoundBeats.Web/SoundBeats.Web.csproj --verbose
```

