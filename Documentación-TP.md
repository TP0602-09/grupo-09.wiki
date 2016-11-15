## Como pensamos el modelo?

Este modelo está pensado para que cuando se quiera agregar un nuevo juego. Solo haya que definir el json de configuración y llegado el caso, agregar alguna regla.
La idea de nuestro modelo es que las reglas sean generales y puedan aplicarse a mas de un juego y mezclarlas para definir nuevas variantes de los juegos.


## Como diseñamos el modelo?

**Para la primer iteración**, nuestro modelo diferenciaba tipos de celdas (modificables, con valor fijo y con dos valores). Para la creación de las distintas celdas y de los distintos juegos usábamos el patrón factory method. Teníamos una vista que era manejada por un controlador. Cuando la vista se modificaba el controlador actualizaba el modelo a través del patrón observer. Teníamos una clase Board que contenía todos los diferentes sectores en los que estaba dividido el tablero.
Y teníamos una lista de reglas que se validaban sobre todos los sectores.

**Para la segunda iteración**, cambiamos un poco el enfoque, arrancando casi desde cero. Si bien mantuvimos la idea de tener el tablero dividido en sectores, cada uno con sus respectivas celdas y una lista de reglas las cuales se iban a validar para todos los sectores. Hicimos mas genérica la implementación. En lugar de distinguir entre tipos de celdas, solo teníamos una clase Cell y una clase Vorterix. La diferencia entre estas clases es que celda puede contener un valor y 
el vértice no. También definimos tipos de jugadas con las clases ValuePlay y JoinPlay, que diferencian las jugadas del tipo ingresar un valor y las de tipo unión.
La entrada del usuario ya no era más a través de una vista sino que paso a ser un input por archivo json. Ademas del archivo de configuración del juego donde definimos los diferentes sectores con sus valores (si lo tienen), sus celdas (o vértices) con sus valores (en el caso de tenerlo) y su posición y la lista de reglas a validarse. Se le suma un archivo con los 'inputs' es decir las diferentes jugadas que se van a realizar. Este archivo generaba un listado de jugadas (ya sean ValuePlay o JoinPlay) sobre el cual se iteraba y cada jugada sabia como 'hacerse' a si misma. Luego de realizar una jugada se validaba el estado del tablero, en el caso de resultar invalido, la jugada se deshacía y se volvía al estado anterior.
Una vez realizadas todas las jugadas se procedía a validar el tablero final y determinar según su estado si se había ganado o no. Se mostraba por pantalla un objeto json que contenía el listado de jugadas y el tablero final con todas sus celdas (o vértices) y sus valores o uniones.

**Para la tercera iteración** no hicimos prácticamente cambios sobre el modelo. La implementación del 'undo' fue solamente agregar una nueva jugada UndoPlay, que lo que hacia era tomar la ultima jugada ejecutada (obtenida de una pila de jugadas que se va generando a medida que se ejecuta una jugada) y aplicarle el deshacer que habíamos implementado en la iteración dos. En esta iteración si una jugada genera un tablero con estado invalido, el mismo sigue en ese estado y la forma de volverlo a un estado valido es usando el deshacer.
Para la implementación de dos juegos nuevos lo que hicimos fue ver que reglas necesitábamos para poder jugarlos. Notamos que solos necesitábamos agregar tres reglas nuevas y reutilizar algunas de las que ya teníamos para que funcionaran.


## Idea central

La idea de nuestro modelo entonces, es tener un conjunto de reglas que cada juego sabrá según su configuración cuales debe usar, y cada regla sabe como validarse
a si misma. 


## Implementación de las reglas

Para la implementación de las reglas utilizamos template method. Definimos una regla genérica con varios pasos, como ser tomar los sectores desde el tablero,
chequearlos uno por uno. Y cada regla definía cuando era valido un sector.
