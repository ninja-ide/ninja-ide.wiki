### Git
TODO

### Coding
- Do not put your name in the files you edit, the source code is made by all of us!
- Respect margin at 79th character (PEP8).
- Write CONSTANTS names in upper case.
- Comment your code! (if you didn't comment your code: GOTO Comment).
- Imports order:
  - Python Base Modules
  - Third Party Modules
  - NINJA modules
- Be PEP8 compliant (NINJA-IDE helps you with this!).
- Remove trailing whitespaces and include a blank line at the end of the file (NINJA-IDE helps you with this too!).
- Save the UI texts in the translations.py module:
```python
# ninja_ide.translatios.py
TR_MY_TEXT = tr("NINJA-IDE", "I'm Batman!")

# some UI component
from ninja_ide import translations

label_batman = QLabel(translations.TR_MY_TEXT)
```
- Use camelCase for Qt signals:
```python
class Editor(QPlainTextEdit):
    cursorPositionChanged = pyqtSignal(int, int)
    fontChanged = pyqtSignal("QString")
    highlightCheckerUpdated = pyqtSignal("PyQt_PyObject")
```