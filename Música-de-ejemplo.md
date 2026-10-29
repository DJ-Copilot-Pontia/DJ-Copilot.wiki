# ¿Dónde está la música?

He creado un _contenedor de blobs_ de azure con un montón de música. Tenemos temas súper modernos de Afro House, Deep House y Organic House.

## ¿Qué es un contenedor de blobs?

Un contenedor de blobs es como un disco duro en la nube.  Se accede a su contenido mediante el protocolo _http_.

Por defecto, cuando lo creas, solo puedes acceder a los archivos si tienes la URL del archivo. Por ejemplo, uno de los temas está en la siguiente URL: [Afro House/Double Drop - A Partir De Agora (Original Mix) [OLUMO].aiff](https://digi21.blob.core.windows.net/djcopilot/Afro%20House/Double%20Drop%20-%20A%20Partir%20De%20Agora%20(Original%20Mix)%20[OLUMO].aiff)

El problema es que si no tienes la URL, no puedes saber qué más archivos hay ahí.

## ¿Cómo puedo enumerar los temas que tiene el contenedor?

En Azure existe un concepto llamado _SAS (Shared Access Signature)_ que es un enlace que puedes crear con la URL del contenedor que tiene permisos especiales. Cuando lo creas, puedes especificar muchos parámetros, como la fecha de caducidad del SAS, los permisos (lectura, escritura, creación, eliminación, listar, etc.). 

Si dispones de un SAS, puedes acceder al recurso con los permisos necesarios (por ejemplo, si el SAS incluye la "L" de _list_, te permite enumerar los objetos que tiene).

<img width="586" height="668" alt="sas" src="https://github.com/user-attachments/assets/7e5f504a-b68d-4bb9-b26c-d448f0553a23" />

## ¿Dónde está el SAS para enumerar las canciones del contenedor?

He creado en este repositorio el entorno "develop". En ese entorno he creado una variable de entorno con nombre `AZURE_SAS_URL` con la URL para enumerar los objetos de ese contenedor de blobs. Esta variable de entorno tendremos que utilizarla en los contenedores Docker o en los GitHub Actions que creemos.

No lo he creado como secreto para que podáis copiarlo y pegarlo en vuestros ordenadores. Yo, personalmente, que uso Windows, lo he puesto como variable de entorno de mi usuario.

## ¿Cómo enumero los objetos que tiene un contenedor si tengo un SAS que me permita listar?

La forma más sencilla de conectarte con el conenedor es utilizar el paquete de Python: `azure-storage-blob`.

Tenemos dos formas como ya sabéis:

```cmd
pip install azure-storage-blob
```

O con un archivo requirements.txt con el siguiente contenido:

```
azure-storage-blob>=12
```

y luego ejecutando:

```cmd
pip install -r requirements.txt
```

Luego tenemos que hacer el siguiente guion que enumera las carpetas y las canciones de estas:

```python
import os
from collections import defaultdict
from urllib.parse import urlsplit, urlunsplit
from azure.storage.blob import ContainerClient

EXTENSIONES = {".mp3", ".wav", ".flac", ".aiff", ".aif", ".m4a", ".ogg"}

sas_url = os.environ["AZURE_SAS_URL"]  # URL del contenedor con el SAS token
contenedor = ContainerClient.from_container_url(sas_url)

def listar_canciones():
    canciones = defaultdict(list)
    for blob in contenedor.list_blobs():
        carpeta, _, nombre = blob.name.rpartition("/")

        if os.path.splitext(nombre)[1].lower() in EXTENSIONES:
            url = contenedor.get_blob_client(blob.name).url
            # Quita el SAS token (la parte después de "?")
            url = urlunsplit(urlsplit(url)._replace(query=""))
            canciones[carpeta or "(raíz)"].append(url)

    return canciones

canciones = listar_canciones()
for carpeta in sorted(canciones):
    print(f"\n{carpeta} ({len(canciones[carpeta])} canciones)")
    for url in sorted(canciones[carpeta]):
        print(f"  {url}")
```

