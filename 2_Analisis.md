## Actores principales:

* Usuario: 
> 
Es quien interactúa con el sistema, crea listas, registra nombres y consulta canciones

***

## Entidades:

* Canción: Representa cada elemento de la lista musical
> 
Atributos: Nombre, Artista, DuraciónSegundos.

* Lista de Reproducción
> 
Estructura: Dictionary<string, List<Cancion>>
> 
Cada clave es el nombre de la lista y cada valor es su lista de canciones.

* Usuario (Entidad del sistema)
> 
Contiene: Nombre y sus listas de reproducción.

***

## Gestor:

* Catálogo de Canciones (GestorCanciones): 
> 
Se encarga de administrar todas las canciones disponibles.
> 
Funciones relacionadas:

1. Agregar canción al catálogo
2. Buscar canciones por nombre
3. Ordenar canciones por duración (QuickSort)
4. Mostrar canciones disponibles

***

## Servicios:

* Coordinación del Sistema (ServicioMusica): 
> 
Controla la interacción entre usuarios y listas.
> 
Funciones:

1. Registrar usuarios
2. Buscar usuarios
3. Permitir la creación de listas
4. Acceso al gestor de canciones