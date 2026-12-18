# Libreta de lecturas

App web instalable (PWA) para llevar un índice de los libros que lees: personajes, lugares, grupos y glosario, con enlaces automáticos entre fichas, relaciones, sagas y árbol genealógico.

- Funciona en Android y iPhone, sin internet una vez instalada.
- Los datos se guardan solo en el teléfono (IndexedDB). En Ajustes hay copia de seguridad y restauración.
- Es un solo archivo `index.html`, más `sw.js` (funcionamiento sin conexión) y `manifest.webmanifest` (instalación).

## Publicar cambios

1. Edita los archivos.
2. Cambia `VERSION` en `sw.js` (por ejemplo `libreta-v2`).
3. `git commit` y `git push`. GitHub Pages se actualiza en uno o dos minutos.
