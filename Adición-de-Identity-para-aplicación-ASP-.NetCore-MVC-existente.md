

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

Select the + button to create a new Data context class. Accept the default value or specify a class (for example, MyApplication.Data.ApplicationDbContext).
Select Add.