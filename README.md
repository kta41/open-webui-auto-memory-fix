# Auto Memory Fix for Open WebUI

Esta es una versión corregida de la función original de `@nokodo`. 

### 🛠️ Mejoras incluidas:
* **Fix RuntimeWarning:** Añadido `await` en la llamada a `Users.get_user_by_id`.
* **Fix Delete Memory:** Corregido el error de argumentos faltantes (`request`) al borrar memorias.
* **Robust JSON Parsing:** Añadido soporte para limpiar la respuesta del LLM (evita errores cuando el modelo añade texto antes del JSON).

### 🚀 Instalación
Copia el contenido de `auto_memory.py` en la sección de **Funciones** de tu Open WebUI.
