# Instrucciones para Agregar Imágenes desde Instagram

## Paso a Paso

### 1. Acceder a Instagram de Artia
Visita: https://www.instagram.com/artia.taller/

### 2. Descargar las Imágenes

#### Método Recomendado (Navegador):
1. Abre Instagram en tu navegador (Chrome, Firefox, Safari)
2. Navega a la publicación que contiene la imagen
3. Haz clic derecho sobre la imagen
4. Selecciona "Guardar imagen como..." o "Save image as..."
5. Guarda la imagen en la carpeta `images/` con el nombre correspondiente

#### Método Alternativo (Móvil):
1. Abre la app de Instagram
2. Ve a la publicación
3. Toca los tres puntos (⋯)
4. Selecciona "Descargar" o "Download" (si está disponible)
5. Transfiere la imagen a tu computadora y colócala en la carpeta `images/`

### 3. Nombres de Archivos

Asegúrate de usar estos nombres exactos:

**Imagen Principal:**
- `hero-main.jpg` - Una foto representativa del taller o de mujeres creando manualidades

**Videos (Thumbnails):**
- `video-bordado.jpg` - Imagen relacionada con bordado
- `video-pintura.jpg` - Imagen relacionada con pintura en tela
- `video-macrame.jpg` - Imagen relacionada con macramé
- `video-ceramica.jpg` - Imagen relacionada con cerámica

**Productos (Kits):**
- `kit-bordado.jpg` - Foto del kit de bordado completo
- `kit-pintura.jpg` - Foto del kit de pintura textil
- `kit-macrame.jpg` - Foto del kit de macramé
- `kit-ceramica.jpg` - Foto del kit de cerámica

**Artículos:**
- `articulo-bienestar.jpg` - Imagen relacionada con bienestar y sanación
- `articulo-mindfulness.jpg` - Imagen relacionada con mindfulness
- `articulo-comunidad.jpg` - Imagen de mujeres trabajando juntas

### 4. Optimizar las Imágenes

Antes de subir, optimiza las imágenes para que la página cargue más rápido:

1. Ve a [TinyPNG](https://tinypng.com/)
2. Arrastra las imágenes a la página
3. Descarga las versiones optimizadas
4. Reemplaza los archivos originales en la carpeta `images/`

### 5. Verificar

1. Abre `index.html` en tu navegador
2. Verifica que todas las imágenes se muestren correctamente
3. Si alguna imagen no aparece, verifica que:
   - El nombre del archivo sea exactamente el mismo (incluyendo mayúsculas/minúsculas)
   - El archivo esté en la carpeta `images/`
   - El formato sea JPG o PNG

## Notas Importantes

- Las imágenes deben ser de buena calidad pero optimizadas para web
- El sitio mostrará un gradiente de colores si una imagen no se encuentra (fallback)
- Puedes agregar más imágenes siguiendo el mismo patrón de nombres
- Si cambias el nombre de un archivo, actualiza también la referencia en `index.html`

## Estructura de Carpetas

```
Artia/
├── images/
│   ├── hero-main.jpg
│   ├── video-bordado.jpg
│   ├── video-pintura.jpg
│   ├── video-macrame.jpg
│   ├── video-ceramica.jpg
│   ├── kit-bordado.jpg
│   ├── kit-pintura.jpg
│   ├── kit-macrame.jpg
│   ├── kit-ceramica.jpg
│   ├── articulo-bienestar.jpg
│   ├── articulo-mindfulness.jpg
│   ├── articulo-comunidad.jpg
│   └── README.md
├── index.html
├── styles.css
└── script.js
```

