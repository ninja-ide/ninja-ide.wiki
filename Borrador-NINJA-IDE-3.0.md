*Notas, apuntes, diagramas, etc, etc para la versión 3.0*

***

## NINJA Theme
Seria buena idea tener una definición de la paleta de colores (`QPalette`) en un archivo, quizás algo como un `json`. Además un archivo `.qss` para la hoja de estilo, en un principio, la versión 3.0 tenía cosas más complejas como subclasificar un `QProxyStyle` y dibujar a mano algunos widgets, pero podemos hacerlo mejor y con menos esfuerzo utilizando `Style Sheet`.

Entonces, necesitariamos la definición de la paleta de colores, algo como:
```json
{
  "name": "Dark Ninja",
  "stylesheet": "default",
  "palette": {
    "Base": "",
    "Window": "",
    "ButtonText": ""
  }
}
```
Como se puede ver, quizás se pueda relacionar la paletta con un `qss`.

### Colores en archivos QML
En esta nueva versión, estamos aprovechando `QML` para mejorar la UI, debemos de alguna forma compartir los colores de la paleta con QML, varias opciones:

- Como propiedad: `setContextProperty("theme", qml_dict_colors)`.
- Hacer uso de `SystemPalette`.

## Flujo de inicialización
*ToDo:* Algún diagrama mostrando los pasos detalladamente desde la ejecución de ninja hasta la inicialización de todo lo relacionado al tema de colores.