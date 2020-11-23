A través de los siguientes pasos ud podrá crear una solución .NETCore diseñada para cumplir una Arquitectura de software llamada "[Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)" sencilla y que contempla aspectos en diseño fundamentales para crear un aplicación de fácil mantenimiento y testeo.

En los pasos que se darán a continuación, se creará una solución de Visual Studio llamada "**SoundBeats**". Todos los proyectos relacionados a dicha solución, tendrán como prefijo "SounBeats", p.ej, "SoundBeats.Web".

![NetCoreLogo](https://utech.academy/wp-content/uploads/2019/03/NET_core.png)

## Creación de la solución desde CLI (Command Line Interface)

Los siguientes pasos los debe ejecutar desde consola de Windows o bash de Linux/OS.
1. Destine una carpeta de su sistema para la creación del proyecto. 

2. Cree la carpeta con el nombre que llevara su solución de Visual Studio 2019 / VS Code

```console
mkdir SoundBeats
``` 

3. Ingrese a la carpeta recién creada.

```console
cd SoundBeats
```

4. Cree la solución de Visual Studio; al ejecutar el siguiente comando, _dotnet _tomará como nombre de la solución, el nombre de la carpeta contenedora.

```console
dotnet new sln
```

```console
dotnet new globaljson --sdk-version 3.1
``` 

5. Cree los proyectos de biblioteca de clase de acuerdo al modelo de arquitectura elegido.

* Para la Lógica de Negocio (Business Layer o AppCore Layer)

```console
dotnet new classlib -o src\SoundBeats.Core -f "netcoreapp3.1"
```

```console
dotnet sln add src\SoundBeats.Core\SoundBeats.Core.csproj
```

* Para acceso a datos (Infrastructure)

```console
dotnet new classlib -o src\SoundBeats.Infrastructure -f "netcoreapp3.1"
```

```console 
dotnet sln add src\SoundBeats.Infrastructure\SoundBeats.Infrastructure.csproj
```

6. Cree un proyecto web MVC con autenticación individual.

```console
dotnet new mvc -o src\SoundBeats.Web -f "netcoreapp3.1" --auth Individual --razor-runtime-compilation
```

```console
dotnet sln add src\SoundBeats.Web\SoundBeats.Web.csproj
```

7. Establezca la referencia para el proyecto _**SoundBeats.Infrastructure**_.

```console
dotnet add src\SoundBeats.Infrastructure\SoundBeats.Infrastructure.csproj reference src\SoundBeats.Core\SoundBeats.Core.csproj
```

8. Establezca las referencias para el proyecto _**SoundBeats.Web**_

```console
dotnet add src\SoundBeats.Web\SoundBeats.Web.csproj package Microsoft.AspNetCore.Identity.EntityFrameworkCore --version 3.1.10
dotnet add src\SoundBeats.Web\SoundBeats.Web.csproj package Microsoft.AspNetCore.Identity.UI --version 3.1.10
dotnet add src\SoundBeats.Web\SoundBeats.Web.csproj package Microsoft.AspNetCore.Diagnostics.EntityFrameworkCore --version 3.1.10
dotnet add src\SoundBeats.Web\SoundBeats.Web.csproj package Microsoft.AspNetCore.Mvc.Razor.RuntimeCompilation --version 3.1.10
dotnet add src\SoundBeats.Web\SoundBeats.Web.csproj package Microsoft.EntityFrameworkCore --version 3.1.10
dotnet add src\SoundBeats.Web\SoundBeats.Web.csproj package Microsoft.EntityFrameworkCore.Sqlite --version 3.1.10
dotnet add src\SoundBeats.Web\SoundBeats.Web.csproj package Microsoft.EntityFrameworkCore.Tools --version 3.1.10
dotnet add src\SoundBeats.Web\SoundBeats.Web.csproj package Microsoft.EntityFrameworkCore.Design --version 3.1.10
dotnet add src\SoundBeats.Web\SoundBeats.Web.csproj package MySql.Data.EntityFrameworkCore
```

10. El proyecto **_SoundBeats.Infrastructure_** requiere el paquete _MySqlData.EntityFrameworkCore_, se debe agregar con el siguiente comando:

```console
dotnet add src\SoundBeats.Infrastructure\SoundBeats.Infrastructure.csproj package Microsoft.AspNetCore.Identity --version 2.2.0
dotnet add src\SoundBeats.Infrastructure\SoundBeats.Infrastructure.csproj package Microsoft.AspNetCore.Identity.EntityFrameworkCore --version 3.1.10
dotnet add src\SoundBeats.Infrastructure\SoundBeats.Infrastructure.csproj package Microsoft.EntityFrameworkCore.Tools --version 3.1.10
dotnet add src\SoundBeats.Infrastructure\SoundBeats.Infrastructure.csproj package Microsoft.EntityFrameworkCore.Design --version 3.1.10
dotnet add src\SoundBeats.Infrastructure\SoundBeats.Infrastructure.csproj package MySql.Data.EntityFrameworkCore
```

11. Finalmente en el proyecto _**SoundBeats.Web**_ instala el paquete de Nuget _Microsoft.EntityFrameworkCore_ con el comando:

```console
dotnet add src\SoundBeats.Web\SoundBeats.Web.csproj package Microsoft.EntityFrameworkCore --version 3.1.10
```

```console
dotnet add src\SoundBeats.Web\SoundBeats.Web.csproj package Microsoft.EntityFrameworkCore.Tools --version 3.1.10
```

```console
dotnet add src\SoundBeats.Web\SoundBeats.Web.csproj package Microsoft.EntityFrameworkCore.Design --version 3.1.10
```

y se instala el paquete de MySql.Data.EntityFrameworkCore

```console
dotnet add src\SoundBeats.Web\SoundBeats.Web.csproj package MySql.Data.EntityFrameworkCore
```

12. Abra su solución con VS2019.