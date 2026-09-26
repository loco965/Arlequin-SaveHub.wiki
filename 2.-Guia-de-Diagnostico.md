# 🩺 Guía Avanzada de Diagnóstico y Solución de Problemas

Arlequin SaveHub incorpora un motor de diagnóstico en profundidad diseñado para auditar paso a paso cómo se procesa cada juego en tu sistema. Si un juego instalado no aparece en la interfaz o quieres verificar sus rutas, esta guía te ayudará a solucionarlo.

## 1. Cómo usar el botón "Diagnóstico"
1. Pulsa el botón **🩺 Diagnóstico** en la barra superior de la aplicación.
2. Introduce el nombre del juego (puedes escribir un nombre aproximado).
3. Se abrirá una ventana de texto con el árbol completo de ejecución del script.

## 2. Cómo interpretar los Logs (`app.log`)
El programa genera un registro detallado en la ruta local:  
`%LOCALAPPDATA%\APP GameSaves\app.log`

Los mensajes clave que debes buscar son:
* `INFO | Match aproximado`: Indica que el programa ha emparejado un juego del launcher con la base de datos usando similitud de texto porque no había un ID numérico directo.
* `WARNING | No existe el backup activo`: El sistema detectó que eliminaste o moviste la carpeta principal en tu escritorio y va a recurrir de forma segura a la copia histórica fechada más reciente.
* `ERROR | Robocopy falló`: Windows ha bloqueado la transferencia de archivos. Revisa si un antivirus o los permisos de administrador están interfiriendo.

## 3. Estados especiales del Escaneo
* **Ruta Prevista:** Esto significa que el mecanismo de Arlequin sabe perfectamente dónde guarda los datos el juego, pero la carpeta física no existe en tu PC. **Solución:** Abre el juego en Steam/Epic, juega 1 minuto para que guarde partida por primera vez y el programa lo moverá automáticamente a "Localizados".
* **Sin Datos de Guardado Conocidos:** El manifest reconoce el título, pero está etiquetado como juego 100% online (como *Valorant* o *Counter-Strike 2*). El programa no mostrará rutas porque no hay archivos físicos locales que se puedan perder en este equipo.
