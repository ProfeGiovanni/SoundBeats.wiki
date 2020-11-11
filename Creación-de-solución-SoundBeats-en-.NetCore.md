A través de los siguientes pasos ud podrá crear una solución .NETCore diseñada para cumplir una Arquitectura de software llamada "[Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)" sencilla y que contempla aspectos en diseño fundamentales para crear un aplicación de fácil mantenimiento y testeo.

En los pasos que se darán a continuación, se creará una solución de Visual Studio llamada "**SoundBeats**". Todos los proyectos relacionados a dicha solución, tendrán como prefijo "SounBeats", p.ej, "SoundBeats.Web".

![NetCoreLogo](https://utech.academy/wp-content/uploads/2019/03/NET_core.png)


## Requerimientos
Ud debe tener instalado **.NETCore** en su máquina, ya sea de sistema operativo Windows, Linux o MacOs. Si no lo ha instalado, visite la siguiente página y siga las instrucciones que allí le señalan:<br>
https://dotnet.microsoft.com/download


## Creación de la solución desde CLI (Command Line Interface)

Los siguientes pasos los debe ejecutar desde consola de Windows o bash de Linux/OS.
1. Destine una carpeta de su sistema para la creación del proyecto. 

2. Cree la carpeta con el nombre que llevara su solución de Visual Studio 2019 / VS Code

`mkdir SoundBeats` 

3. Ingrese a la carpeta recién creada.

`cd SoundBeats`

4. Cree la solución de Visual Studio; al ejecutar el siguiente comando, _dotnet _tomará como nombre de la solución, el nombre de la carpeta contenedora.

`dotnet new sln`

`dotnet new globaljson --sdk-version 3.1` 

5. Cree los proyectos de biblioteca de clase de acuerdo al modelo de arquitectura elegido.
* Para la Lógica de Negocio (Business Layer o AppCore Layer)

`dotnet new classlib -o src\SoundBeats.Core -f "netcoreapp3.1"`

`dotnet sln add src\SoundBeats.Core\SoundBeats.Core.csproj`

* Para acceso a datos (Infrastructure)
`dotnet new classlib -o src\SoundBeats.Infrastructure -f "netcoreapp3.1"`

`dotnet sln add src\SoundBeats.Infrastructure\SoundBeats.Infrastructure.csproj`

6. Cree un proyecto web MVC con autenticación individual.

`dotnet new mvc -o src\SoundBeats.Web -au "Individual"`

`dotnet sln add src\SoundBeats.Web\SoundBeats.Web.csproj`

7. Establezca la referencia para el proyecto _**SoundBeats.Infrastructure**_.

`dotnet add src\SoundBeats.Infrastructure\SoundBeats.Infrastructure.csproj reference src\SoundBeats.Core\SoundBeats.Core.csproj`

8. Establezca las referencias para el proyecto _**SoundBeats.Web**_

`dotnet add src\SoundBeats.Web\SoundBeats.Web.csproj reference src\SoundBeats.Core\SoundBeats.Core.csproj`

`dotnet add src\SoundBeats.Web\SoundBeats.Web.csproj reference src\SoundBeats.Infrastructure\SoundBeats.Infrastructure.csproj`

9. Agregue el proyecto a control de código fuente y el repositorio remoto; para este ejemplo se utilizará el actual repositorio git, reemplace la ubicación remota a la de su proyecto.

`git init`

`git remote add origin https://github.com/ProfeGiovanni/SoundBeats.git`

10. El proyecto **_SoundBeats.Infrastructure_** requiere el paquete _MySqlData.EntityFrameworkCore_, se debe agregar con el siguiente comando:

`dotnet add src\SoundBeats.Infrastructure\SoundBeats.Infrastructure.csproj package MySql.Data.EntityFrameworkCore`

11. Finalmente en el proyecto _**_SoundBeats.Web**_ instala el paquete de Nuget _Microsoft.EntityFrameworkCore.Design_ con el comando:

`dotnet add src\SoundBeats.Web\SoundBeats.Web.csproj package Microsoft.EntityFrameworkCore.Design`