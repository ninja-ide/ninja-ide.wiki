## Introducción
Decidimos que la nueva versión de Ninja-IDE (3.0 Lawgiver) va a tener un sistema de configuraciones "sin UI", es decir, queremos reemplazar el clásico widget de Preferencias, por un Editor, sip, como lo hace VS Code o Sublime Text :smile:.

Si bien esto de pasar de una interfáz para las configuraciones a editar un texto podría ser más complicado para los usuarios, creo que se le recompensa con un sistema flexible.
 
## Due Time
En un mes esto debería estar listo y testeado.

## No se me ocurre un título
![](https://github.com/centaurialpha/centaurialpha.github.io/blob/master/img/Drawing%20(1).png)

La idea es que el editor de la izquierda esté en modo **read only** y tenga cargadas las configuraciones por default, el editor de la derecha debería estar vacío y el usuario *pisaría* las configuraciones por default. Al momento de guardar, un objeto debería tomar el texto del editor y fijarse qué configuraciones han sido sobreescritas y actualizar las settings en memoria (un dict?).

Además... los editores deben tener features para texto JSON:
- Code Folding
- Syntax Highlighting
- Algunas extensiones (brace matching, highlight brackets, etc...)

## Code Folding
La clase `ninja_ide.gui.editor.side_area.code_folding.BaseCodeFolding` y todo el código de ahí, simplifica la implementación de esta feature.

## Syntax Highlighting
Para esto se deberá crear un archivo `json.json` y ubicarlo en `ninja_ide.gui.editor.syntaxes`, dentro del archivo crear las expresiones regulares necesarias para resaltar el código JSON, para guiarse está el archivo `python.json`.

## Extensiones
Los 2 editores deberían ser subclases de `ninja_ide.gui.editor.base_editor.BaseEditor` y ubicar las extensiones en ellos, las extensiones están en `ninja_ide.gui.editor.extensions`.  

Más o menos eso sería lo mínimo quizás lo que queremos desde el punto de vista de GUI. Ahora...

## Core
Cómo caraj#* hacemos funcionar esto?
Bueno, a tirar ideas, dejo las mías:

Me imagino un objeto `ConfigurationModel` que se va a encargar de tomar la data por default (un json) y parsear, parsear por que quizá el json no solo tenga información de las configuraciones y sus values, sino tambien puede tener más metadata, por ejemplo:

```json
{
    "editor": {
        "tab_size": {
            "title": "Tab Size",
            "description": "lalalalalalala",
            "default": 4
        },
        "cursor_width": {
            "title": "Cursor Width",
            "description": "lalalsdajsdlajsd",
            "default": 3
        },
    }
}
```

Un servicio `ConfigurationService` que se va a registrar en el IDE y va a ser el punto de entrada y salida de las configuraciones y sus valores:

```python
config_service = IDE.get_service("configuration")
tab_size = config_service.get_value("editor.tab_size")
.
.
.
config_service.set_value("editor.cursor_width", 10)
```
----
```python
import time
while True:
    time.sleep(5)
    print("Página en construcción...")
```
## Material de estudio
[VS Code](https://github.com/Microsoft/vscode/tree/master/src/vs/platform/configuration), no entiendo mucho TypeScript pero estoy seguro que con Python sale más lindo :ok_hand: 