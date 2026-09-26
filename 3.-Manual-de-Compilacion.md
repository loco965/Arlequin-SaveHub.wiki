# 🛠️ Manual de Compilación (Generar el archivo .exe)

Esta guía explica cómo empaquetar de forma limpia el código fuente de **Arlequin SaveHub** en un único archivo ejecutable (`.exe`) independiente para Windows utilizando **PyInstaller**.

## 📋 Requisitos previos
Antes de empezar, asegúrate de tener instalado Python 3.10 o superior y las herramientas de desarrollo en tu consola de comandos de Windows (CMD):

```bash
pip install pyinstaller pyyaml
```

## ⚙️ Comando de compilación oficial
Abre la consola en la carpeta raíz donde se encuentra tu archivo `Arlequin_SaveHub.py` junto al archivo `icono.ico` y ejecuta de forma exacta el siguiente comando:

```bash
pyinstaller --onefile --windowed --uac-admin --icon=icono.ico Arlequin_SaveHub.py
```

### 🔍 Explicación de los modificadores utilizados:
* `--onefile`: Consolida todo el intérprete de Python, las librerías (`pyyaml`) y el script en un único archivo ejecutable autoejecutable.
* `--windowed`: Evita que se abra la ventana negra de la consola de comandos de fondo al iniciar la aplicación gráfica de Tkinter.
* `--uac-admin`: **Crucial.** Modifica el manifiesto interno del ejecutable para obligar a Windows a solicitar privilegios de Administrador en cuanto el usuario haga doble clic, garantizando que el "Fail-Safe" de comprobación de permisos funcione de entrada.
* `--icon=icono.ico`: Incrusta de forma nativa tu archivo de icono en el ejecutable para que se muestre correctamente en el Explorador de Windows y en la barra de tareas.

## 📦 Resultado
Una vez finalice el proceso, PyInstaller creará una carpeta llamada **`dist/`**. Dentro de ella encontrarás tu archivo listo: **`Arlequin_SaveHub.exe`**.
