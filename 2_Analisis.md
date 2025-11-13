## 👥 Actores del Sistema

### Usuario 
- **Rol**: Interactúa directamente con la aplicación de consola
> 
Es quien interactúa con el sistema, crea listas, registra nombres y consulta canciones

***

## 👤 Entidades:

### 🎵 Entidad Canción: Representa cada elemento de la lista musical
> 
Atributos: Nombre, Artista, DuraciónSegundos.

### ✨ Lista de Reproducción
> 
Estructura: Dictionary<string, List<Cancion>>
> 
Cada clave es el nombre de la lista y cada valor es su lista de canciones.

### 👤 Entidad Usuario: (Entidad del sistema)
> 
Contiene: Nombre y sus listas de reproducción.

***

🔍 GestorCanciones - Catálogo Musical
Responsabilidades:
*  ✅ Gestión del inventario completo de canciones
*  ✅ Búsqueda inteligente con 5 niveles de coincidencia:
1. Coincidencia exacta en nombre
2. Coincidencia exacta en artista
3. Coincidencia parcial en nombre
4. Coincidencia parcial en artista
5. Búsqueda por palabras múltiples
* ✅ Algoritmo QuickSort para ordenamiento por duración
* ✅ Visualización formateada del catálogo

***

🔄 ServicioMusica - Coordinador Central
Responsabilidades:

* ✅ Registro y búsqueda de usuarios 
* ✅ Coordinación entre usuarios y gestor de canciones
* ✅ Punto único de acceso para operaciones del sistema
* ✅ Mantenimiento del estado global de la aplicación