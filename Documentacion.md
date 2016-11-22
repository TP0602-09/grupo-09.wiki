## Como pensamos el modelo?

Al intentar definir el modelo, se propuso como objetivo lograr que se puedan cargar juegos por medio de un archivo de configuracion, de forma tal que no sea necesario implementar nuevas soluciones para lograrlo. 
La idea de nuestro modelo es que las reglas sean lo suficientemente atómicas como para que puedan aplicarse distintos juegos y al utilizarlas en conjunto, definir nuevas variantes de juegos.


## Como diseñamos el modelo?

**Para la primer iteración**, nuestro modelo diferenciaba tipos de celdas (modificables, con valor fijo y con dos valores). Para la creación de las distintas celdas y de los distintos juegos usábamos el patrón factory method. Teníamos una vista que era manejada por un controlador. Cuando la vista se modificaba el controlador actualizaba el modelo a través del patrón observer. Teníamos una clase Board que contenía todos los diferentes sectores en los que estaba dividido el tablero.
Y teníamos una lista de reglas que se validaban sobre todos los sectores.

**Diagrama de Clases - Primer Iteración**
![](https://github.com/TP0602-09/grupo-09/blob/iteracion3/IT1.png)


**Para la segunda iteración**, cambiamos un poco el enfoque, arrancando casi desde cero. Si bien mantuvimos la idea de tener el tablero dividido en sectores, cada uno con sus respectivas celdas y una lista de reglas las cuales se iban a validar para todos los sectores. Hicimos mas genérica la implementación. En lugar de distinguir entre tipos de celdas, solo teníamos una clase Cell y una clase Vorterix. La diferencia entre estas clases, además de representar objetos del tablero distintos, es que la celda puede contener un valor. También definimos tipos de jugadas con las clases ValuePlay y JoinPlay, que diferencian las jugadas del tipo ingresar un valor y las de tipo unión.
La entrada del usuario ya no se realiza a través de una vista, sino que paso a ser un input por archivo json que representa las jugadas. Por lo que para ejecutar nuestro motor de juegos, se requiere el archivo de configuración del juego donde definimos los diferentes sectores con sus valores (si lo tienen), sus celdas (o vértices) con sus valores (cuando corresponda) y su posición, y la lista de reglas a validarse, al cual se le suma un archivo con los 'inputs', donde se especifica, las diferentes jugadas que se van a realizar. Este archivo generaba un listado de jugadas (ya sean ValuePlay o JoinPlay) sobre el cual se iteraba y cada jugada sabia como ejecutarse. Luego de realizar una jugada se validaba el estado del tablero: en el caso de resultar inválido, la jugada se deshacía y se volvía al estado anterior.
Una vez realizadas todas las jugadas se procedía a validar el tablero final y determinar, según su estado, si se había ganado o no. Se mostraba por pantalla un objeto json que contenía el listado de jugadas y el tablero final con todas sus celdas (o vértices) y sus valores o uniones.

**Diagrama de Clases - Segunda Iteración**
![](https://github.com/TP0602-09/grupo-09/blob/iteracion3/IT2.png)


**Para la tercer iteración** no hicimos prácticamente cambios sobre el modelo. La implementación del 'undo' fue solamente agregar una nueva jugada UndoPlay, que lo que hacia era tomar la ultima jugada ejecutada (obtenida de una pila de jugadas que se va generando a medida que se ejecuta una jugada) y aplicarle el deshacer que habíamos implementado en la iteración dos. En esta iteración, si una jugada genera un tablero con estado inválido, el mismo sigue en ese estado y la forma de volverlo a un estado válido es usando la jugada 'Undo'.
Para la implementación de dos juegos nuevos lo que hicimos fue ver que reglas necesitábamos para poder jugarlos. Notamos que solos necesitábamos agregar tres reglas nuevas y reutilizar algunas de las que ya teníamos para que funcionaran.

**Diagrama de Clases - Tercer Iteración**
![](https://github.com/TP0602-09/grupo-09/blob/iteracion3/IT3.png)



## Idea central

La idea de nuestro modelo entonces, es tener un conjunto de reglas, que deberán especificarse a cada juego mediante un archivo de configuración, y cada regla sabe como validarse, en base al estado del tablero.


## Implementación de las reglas

Para la implementación de las reglas utilizamos template method. Definimos una regla genérica con algunos pasos implementados, como son la validación del tablero, la selección de los sectores a validar del mismo, y la iteración sobre  éstos que determina su validez. Luego en la implementación más específicas de las reglas, se encuentra el método que tiene la lógica de validación de los sectores propia de cada regla.


## Comentarios finales

Como ya se ha dicho, se ha realizado un motor de juegos que soporta la creación de juegos mediante un archivo de configuración, tanto para nuevas versiones de juegos ya probados, como para la invención de nuevos juegos mediante la combinación de las reglas ya implementadas.