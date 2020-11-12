## Creación de entidades en proyecto SoundBeats.Core

1. Cree una carpeta desde VS2019/VSCode en el proyecto _**SoundBeats.Core**_ llamada **Domain**. Las clases que debe ingresar a continuación, deberán ser creadas en esta carpeta.

1. Cree una clase llamada Country y reemplace su contenido por el siguiente código:

```cs
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace SoundBeats.Core.Domain
{
    [Table("Country")]
    public class Country
    {
        //[Key]
        public int Id { get; set; }

        [StringLength(80)]
        public string NameEn { get; set; }

        [StringLength(80)]
        public string NameEs { get; set; }

        [StringLength(2)]
        public string ISO2 { get; set; }

        [StringLength(3)]
        public string ISO3 { get; set; }

        public Artist Artist { get; set; }
    }
}
```

3. Cree una clase llamada Artist y reemplace su contenido por el siguiente código:

```cs
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace SoundBeats.Core.Domain
{

    [Table("Artist")]
    public class Artist
    {
        public int Id { get; set; }

        [StringLength(100)]
        public string Name { get; set; }

        public string Biography { get; set; }

        public int CountryId { get; set; }
        public Country Country { get; set; }
    }
}
```