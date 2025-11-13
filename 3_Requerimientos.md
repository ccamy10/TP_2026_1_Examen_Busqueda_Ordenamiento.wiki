# Requerimientos Funcionales
El sistema debe permitir al usuario realizar las siguientes acciones:

👤 **1. Registrar usuarios:**
* El sistema solicitará el nombre del usuario y lo añadirá a la lista de usuarios registrados.
* Cada usuario tendrá sus propias listas de reproducción.

📑 **2. Crear listas de reproducción:**
* Cada usuario podrá crear múltiples listas, identificadas por un nombre único.
* No se permitirán nombres duplicados de listas.

🎵 **3. Agregar canciones a las listas de reproducción:**
* Las canciones solo pueden añadirse si la lista existe.
* El sistema debe mostrar mensajes de confirmación o error según el caso.

🔍 **4. Buscar canciones por nombre:**
* La búsqueda debe ignorar mayúsculas/minúsculas (case-insensitive).
* El sistema devolverá coincidencias parciales del texto buscado.

📃 **5. Ordenar canciones por duración:**
* Se implementará el algoritmo "QuickSort" para ordenar las canciones de menor a mayor duración.

🎶 **6. Mostrar canciones disponibles:**
* El catálogo general de canciones debe poder visualizarse, mostrando nombre, artista y duración en formato "MM:SS".

📖 **7. Mostrar listas de reproducción:**
* Cada lista deberá mostrar todas las canciones agregadas con su formato legible.

⌛ **8. Calcular la duración total de una lista (función auxiliar).**

# Requerimientos No Funcionales

🗂️ **1. Estructura del Proyecto.**
El código debe dividirse en las siguientes carpetas:
* Modelos: Clases base (_Usuario_, _Cancion_)
* Gestores: Control de modelos (_GestorCanciones_)
* Servicios: Coordinación y lógica de alto nivel (_ServicioMusica_)
* Tests: Pruebas unitarias de los componentes

🧪 **2. Pruebas Unitarias.**
Deben incluirse pruebas separadas para cada clase:
* _CancionTests_, _UsuarioTests_, _GestorCancionesTests_, _ServicioMusicaTests_

🚫 **3. Validaciones.**
* Evitar listas duplicadas.
* Manejar errores por listas inexistentes.
* Validar entradas con _int.TryParse()_ para opciones numéricas.
Controlar excepciones con mensajes claros al usuario.

✅ **4. Buenas Prácticas y Principios SOLID.**
* Uso correcto de encapsulamiento, nombres descriptivos y responsabilidad única.
* Implementar un diseño modular que favorezca la escalabilidad y el mantenimiento del sistema.

🧰 **5. Compatibilidad y Mantenimiento.**
* Código legible, con comentarios explicativos.
* Capacidad de ampliación para nuevas funcionalidades (por ejemplo, eliminar canciones o compartir listas).
