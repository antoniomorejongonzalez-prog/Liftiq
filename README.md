# LiftIQ — primera versión PWA

## Qué incluye
- Rutina de 3 días acordada.
- Registro de series, peso, repeticiones y RIR opcional.
- Recuperación de sesión en curso en el mismo navegador.
- Historial de sesiones.
- Registro de peso y cintura.
- Reto de 90 días.
- Ajustes y copia de seguridad JSON exportable/importable.
- Caché básica para abrir la app sin conexión después de la primera carga.

## Privacidad y almacenamiento
Los datos se guardan en localStorage del navegador de este dispositivo. No se envían a un servidor. La copia de seguridad es un archivo JSON que el usuario debe guardar en Archivos/iCloud Drive u otro lugar seguro.

Importante: borrar datos del sitio/navegador puede eliminar los datos locales. Exporta copias periódicas. Esta versión no sincroniza datos entre dispositivos ni tiene cifrado propio del archivo de copia.

## Publicación e instalación en iPhone
Una PWA necesita servirse desde una dirección HTTPS. Sube el contenido de esta carpeta a un hosting estático (por ejemplo GitHub Pages o Netlify). En Safari del iPhone abre esa dirección, pulsa Compartir → Añadir a pantalla de inicio.

## Siguiente fase
Probar el flujo en iPhone, mejorar el temporizador, añadir edición estructurada de ejercicios y verificar el comportamiento de almacenamiento de Safari/iOS.
