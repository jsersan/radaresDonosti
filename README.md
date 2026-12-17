# 📡 Radares Donosti

Aplicación web que muestra sobre un mapa de Google los radares y cámaras de tráfico de San Sebastián (Donostia), utilizando los datos abiertos del Ayuntamiento.

[![GitHub](https://img.shields.io/badge/GitHub-jsersan%2FradaresDonosti-181717?logo=github)](https://github.com/jsersan/radaresDonosti)
[![Licencia](https://img.shields.io/badge/Licencia-GPL--3.0-blue.svg)](LICENSE)
[![HTML5](https://img.shields.io/badge/HTML-5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/es/docs/Web/HTML)
[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/es/docs/Web/JavaScript)
[![Google Maps](https://img.shields.io/badge/Google%20Maps-API-4285F4?logo=googlemaps&logoColor=white)](https://developers.google.com/maps)

## 📋 Descripción

**Radares Donosti** es una aplicación web estática que representa en un mapa interactivo la ubicación de los radares y cámaras de tráfico de Donostia. Cada punto aparece asociado a un marcador y, al pulsarlo, se muestra una ventana con el nombre del dispositivo y una imagen de la cámara cuando está disponible.

El proyecto consume directamente el conjunto de datos abierto de cámaras de tráfico del Ayuntamiento de San Sebastián. No necesita backend, base de datos ni proceso de compilación: toda la lógica se ejecuta en el navegador con HTML, CSS y JavaScript.

La aplicación está pensada como una herramienta visual y educativa para consultar la ubicación de los puntos de control y las cámaras de tráfico de la ciudad.

## ✨ Características

- 🗺️ Mapa interactivo centrado en Donostia.
- 📡 Marcadores para cada radar o cámara de tráfico.
- 🖼️ Ventana emergente con el nombre y la imagen del dispositivo.
- 🌐 Carga de datos directamente desde la API de datos abiertos del Ayuntamiento.
- 🕒 Información actualizada según la disponibilidad del servicio municipal.
- 📱 Diseño a pantalla completa, adaptable a distintos tamaños de ventana.
- 🚀 Sin dependencias, sin instalación de paquetes y sin build.
- 🧩 Código sencillo y fácil de adaptar a otros municipios o fuentes de datos.

## 🛠️ Tecnologías utilizadas

| Tecnología | Uso |
|---|---|
| HTML5 | Estructura de la página y contenedor del mapa |
| CSS3 | Estilos del mapa y diseño a pantalla completa |
| JavaScript (ES6+) | Carga de datos, creación del mapa y gestión de marcadores |
| Google Maps JavaScript API | Renderizado del mapa, marcadores y ventanas de información |
| JSON | Formato de los datos recibidos desde el servicio municipal |
| XMLHttpRequest | Petición del fichero JSON remoto |
| Datos abiertos de Donostia | Fuente de las cámaras y puntos de tráfico |

## 📁 Estructura del proyecto

```text
radaresDonosti/
├── app.js                 # Lógica del mapa, marcadores y ventanas de información
├── img/
│   └── nodisponible.jpg   # Imagen mostrada cuando no hay fotografía disponible
├── index.html             # Página principal y carga de Google Maps
├── LICENSE                # Licencia GPL-3.0
└── README.md              # Documentación del proyecto
```

## 🚀 Puesta en marcha

### Requisitos previos

- Un navegador web moderno (Chrome, Firefox, Edge o Safari).
- Una clave válida de Google Maps JavaScript API.
- Python 3, Node.js o cualquier servidor HTTP local para servir los archivos.

> No es necesario instalar dependencias ni ejecutar `npm install`.

### 1. Clonar el repositorio

```bash
git clone https://github.com/jsersan/radaresDonosti.git
cd radaresDonosti
```

### 2. Configurar la clave de Google Maps

Abre `index.html` y sustituye `apiKey` por tu clave real:

```html
<script
  type="text/javascript"
  src="https://maps.googleapis.com/maps/api/js?key=TU_API_KEY">
</script>
```

Es recomendable restringir la clave en Google Cloud Console por:

- Dominios o direcciones IP desde las que se va a utilizar.
- API de Maps JavaScript.
- Cuotas y alertas de facturación.

No publiques una clave sin restricciones en un repositorio público.

### 3. Arrancar un servidor local

Aunque la aplicación carga los datos desde una URL remota, es recomendable servir los archivos por HTTP para evitar problemas con el protocolo `file://` y con las políticas del navegador.

Con Python:

```bash
python3 -m http.server 8000
```

Con Node.js:

```bash
npx serve .
```

Después abre:

```text
http://localhost:8000
```

## 🔧 Cómo funciona

1. `index.html` carga la API de Google Maps y el script `app.js`.
2. Al cargar la página, `app.js` inicializa el mapa centrado en Donostia.
3. Se solicita el JSON de cámaras de tráfico mediante `XMLHttpRequest`.
4. Al recibir la respuesta, se recorren todos los elementos del array.
5. De cada elemento se obtienen `Nombre`, `Latitud`, `Longitud` e `Imagen`.
6. Las coordenadas con coma decimal se convierten a punto decimal y después a números.
7. Se crea un marcador por cada cámara o radar y se asocia a una ventana de información.
8. Si la imagen empieza por `http`, se muestra la fotografía remota; en caso contrario, se utiliza `img/nodisponible.jpg`.
9. Al pulsar un marcador, se abre la ventana con el nombre y la imagen del dispositivo.

## 📊 Origen y formato de los datos

Los datos se obtienen del portal de datos abiertos del Ayuntamiento de Donostia:

- Fuente: <https://www.donostia.eus/datosabiertos/recursos/camaras-trafico/camarastraficocas.json>
- Formato: JSON.
- Tipo de dato: cámaras y puntos de tráfico de la ciudad.

La aplicación utiliza los siguientes campos:

| Campo | Descripción |
|---|---|
| `Nombre` | Nombre o identificador del radar o cámara |
| `Latitud` | Latitud de la ubicación |
| `Longitud` | Longitud de la ubicación |
| `Imagen` | URL de la imagen de la cámara o valor no disponible |

> La disponibilidad, exactitud y actualización de los datos dependen del servicio publicado por el Ayuntamiento de Donostia.

## 🗺️ Configuración del mapa

El mapa se inicializa en `app.js` con las siguientes coordenadas y nivel de zoom:

```javascript
const LatLong = {
    lat: 43.3072913,
    lng: -1.9914354
};

this.mapa = new google.maps.Map(document.getElementById("mapa"), {
    center: LatLong,
    zoom: 14
});
```

Puedes modificar `lat`, `lng` y `zoom` para centrar la aplicación en otra ciudad o ampliar la zona visible.

## 🎨 Personalización

### Cambiar el icono de los marcadores

En `app.js`:

```javascript
var iconBase = "https://maps.google.com/mapfiles/kml/shapes/";
var icons = {
    radar: {
        name: "radar",
        icon: iconBase + "capital_big_highlight.png"
    }
};
```

Puedes sustituir la URL por un icono propio, un marcador SVG o una imagen alojada en el proyecto.

### Cambiar la fuente de datos

Modifica la variable `fichero` al principio de `app.js`:

```javascript
let fichero = "https://www.donostia.eus/datosabiertos/recursos/camaras-trafico/camarastraficocas.json";
```

El nuevo fichero debe ser un array de objetos con los campos `Nombre`, `Latitud`, `Longitud` e `Imagen`, o adaptar la función `colocarPines` al formato de la nueva fuente.

### Cambiar la imagen por defecto

Sustituye el archivo `img/nodisponible.jpg` por otra imagen con el mismo nombre, o modifica la ruta en `crearInfoWindow`:

```javascript
markerInfo = `<h1>${nombre}</h1>
<img src="img/nodisponible.jpg"
 height="200" width="300"/>`;
```

## 🌐 Despliegue

Al tratarse de una web estática, puede publicarse en cualquier servicio de alojamiento de archivos estáticos:

- GitHub Pages.
- Netlify.
- Vercel.
- Cloudflare Pages.
- Un servidor web propio con Nginx o Apache.

Pasos generales para GitHub Pages:

1. Sube los cambios a la rama principal.
2. Entra en **Settings → Pages** del repositorio.
3. Selecciona la rama y la carpeta raíz.
4. Guarda la configuración y espera a que se publique el sitio.
5. Restringe la clave de Google Maps al dominio de GitHub Pages.

## ⚠️ Limitaciones y notas técnicas

- La aplicación depende completamente de Google Maps JavaScript API.
- La clave incluida en el código debe sustituirse antes de usar el proyecto.
- Los datos se cargan desde un servicio externo: si la URL cambia o deja de estar disponible, el mapa no mostrará puntos.
- Algunas imágenes pueden no estar disponibles o requerir conexión a Internet.
- El navegador puede bloquear la petición remota por políticas CORS; en ese caso, descarga el JSON y sírvelo localmente o utiliza un proxy.
- El filtro de coordenadas debe comprobar que existen tanto la latitud como la longitud antes de crear el marcador.
- La aplicación no incluye pruebas automatizadas ni proceso de compilación.

## 🧭 Posibles mejoras

- [ ] Añadir un panel lateral con la lista de radares y cámaras.
- [ ] Buscar por nombre o zona.
- [ ] Filtrar por tipo de dispositivo.
- [ ] Mostrar la fecha y hora de la última imagen.
- [ ] Añadir geolocalización del usuario.
- [ ] Calcular la ruta hasta un punto seleccionado.
- [ ] Agrupar marcadores para mejorar el rendimiento.
- [ ] Sustituir `XMLHttpRequest` por `fetch`.
- [ ] Gestionar errores de red y respuestas vacías.
- [ ] Externalizar la clave de API y la configuración.
- [ ] Añadir pruebas y validación del JSON.
- [ ] Adaptar la aplicación a otros municipios.

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Para proponer una mejora:

1. Haz un fork del repositorio.
2. Crea una rama con un nombre descriptivo:

```bash
git checkout -b feature/nueva-funcionalidad
```

3. Realiza los cambios y prueba la aplicación en local.
4. Haz commit de tus cambios:

```bash
git commit -m "Añade nueva funcionalidad"
```

5. Sube la rama:

```bash
git push origin feature/nueva-funcionalidad
```

6. Abre una pull request describiendo el cambio.

También puedes abrir una issue para reportar errores, sugerir mejoras o comentar cualquier aspecto del proyecto.

## 📄 Licencia

Este proyecto se distribuye bajo la licencia **GNU General Public License v3.0**. Consulta el fichero [LICENSE](LICENSE) para obtener el texto completo.

## 👤 Autor

**jsersan**

- GitHub: [@jsersan](https://github.com/jsersan)
- Repositorio: [jsersan/radaresDonosti](https://github.com/jsersan/radaresDonosti)

## ⚖️ Aviso legal y seguridad vial

Este proyecto es una herramienta independiente y no está afiliado al Ayuntamiento de Donostia ni a Google. La información sobre radares y cámaras puede estar desactualizada o ser incompleta; verifica siempre las normas de tráfico y las indicaciones oficiales.

No utilices la aplicación mientras conduces. Consulta el mapa únicamente con el vehículo detenido y respeta en todo momento los límites de velocidad y la legislación vial.

---

Hecho con ❤️ para consultar de forma visual los radares y cámaras de tráfico de Donostia.
