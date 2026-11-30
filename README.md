# Tetris Incremental

Juego de Tetris incremental hecho con **Godot 4.7** (renderer Compatibility).

## Características

- Tetris con progresión incremental: puntos, dinero y mejoras.
- Botón para soltar la pieza (*hard drop*).
- **Mejoras:**
  - Vista previa de la siguiente pieza.
  - Hold: intercambia la pieza actual con la siguiente (requiere la vista previa).
  - Bot.
- **Resurrección:** se desbloquea al obtener la mejora del bot. Reinicia puntos, dinero y mejoras; a cambio, cada fila da más dinero y puntos. El multiplicador depende de los puntos obtenidos durante ese renacimiento.
- Botón de pausa.
- Guardado automático del progreso.

## Requisitos

- Godot 4.7

## Cómo ejecutarlo

1. Abre Godot y selecciona **Importar**.
2. Elige el archivo `project.godot` de la carpeta del proyecto.
3. Pulsa **F5** para jugar.

## Archivos principales

- `main.tscn`: escena principal (la interfaz se construye por código).
- `main.gd`
- `board.gd`
- `bot.gd`
- `piece_data.gd`

## Exportar a web

1. **Proyecto → Exportar → Añadir… → Web** (instala las plantillas de exportación si Godot las pide).
2. Deja desactivado **Thread Support**.
3. Exporta a una carpeta vacía con el nombre `index.html`.

Para probarlo localmente, ejecuta dentro de esa carpeta:

```bash
python -m http.server
```

Y abre `http://localhost:8000`.

Para publicarlo en itch.io, comprime en un `.zip` el contenido de la carpeta, súbelo a un proyecto de tipo **HTML** y marca **This file will be played in the browser**.

## Guardado

El progreso se guarda en `user://`. Para abrir la carpeta: **Proyecto → Abrir carpeta de datos del usuario**.

En la versión web se guarda en el navegador (IndexedDB). Se pierde al borrar los datos del sitio y no se comparte entre navegadores o dispositivos.
