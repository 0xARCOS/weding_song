# weding_song

Web móvil para que los invitados de una boda (Rebeca & Denis, 18/09/2026) añadan las canciones y fotos del día, con las que después se prepara un vinilo de recuerdo.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Netlify](https://img.shields.io/badge/Netlify-00C7B7?style=for-the-badge&logo=netlify&logoColor=white)

## Características

La página tiene tres pestañas y un muro común:

- **Buscar canción**: buscador con la API pública de iTunes (título o artista, con portada). Si no aparece, se puede añadir a mano con título y artista.
- **Subir canción**: subida de un audio propio (MP3, máx. 25 MB) a Cloudinary mediante un *upload preset* sin firmar, con barra de progreso.
- **Subir foto**: elegir o hacer una foto con la cámara; se redimensiona y comprime en el navegador (canvas, JPEG) antes de enviarla.
- **Lo que lleváis hasta ahora**: feed con todas las aportaciones (canciones, audios y fotos), con hora y nombre de quien la subió; botón «Actualizar».
- El nombre del invitado se recuerda en `localStorage` para no tener que escribirlo cada vez.

## Tecnologías

- Frontend: un único `index.html` con HTML, CSS y JavaScript sin frameworks (fuentes Playfair Display e Inter de Google Fonts).
- Backend: Netlify Function en TypeScript (`netlify/functions/entries.mts`) expuesta en `/api/entries`:
  - `GET` devuelve todas las entradas, de la más reciente a la más antigua.
  - `POST` guarda una entrada (requiere el campo `type`, límite de 3 MB por petición).
- Almacenamiento: Netlify Blobs (store `wedding-entries`, consistencia fuerte).
- Audios: Cloudinary (subida directa desde el navegador).

## Estructura

```
.
├── index.html                    # Web completa (UI + lógica)
├── netlify.toml                  # Publica la raíz y define la carpeta de funciones
├── netlify/functions/entries.mts # API /api/entries sobre Netlify Blobs
└── package.json                  # @netlify/blobs, @netlify/functions
```

## Ejecutar en local

Necesitas Node.js y la CLI de Netlify (las funciones y Blobs no funcionan abriendo el HTML directamente):

```bash
npm install
npm install -g netlify-cli
netlify dev
```

Para la pestaña «Subir canción» hay que rellenar `CLOUD_NAME` y `UPLOAD_PRESET` en el bloque `CLOUDINARY` al principio del script de `index.html`, con un *upload preset* de tipo *unsigned* de tu cuenta de Cloudinary.

## Despliegue

Pensado para Netlify: `netlify.toml` publica la raíz del repo (sin paso de build) y despliega las funciones de `netlify/functions`. Basta con conectar el repositorio en Netlify o ejecutar `netlify deploy --prod`.

## Autor

Ariel Arcos — [@0xARCOS](https://github.com/0xARCOS)
