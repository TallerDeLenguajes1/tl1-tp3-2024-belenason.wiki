### Ejercicio 6
Es una sección donde se puede compartir documentación e información detallada. Se emplea para compartir contenido extenso sobre el proyecto en el que se está trabajando, como cómo usarlo, cómo lo diseñó o sus principios básicos. Un archivo README indica rápidamente qué puede hacer el proyecto, mientras que se utiliza una wiki para proporcionar documentación adicional.

Para crear una wiki nos dirigimos repositorio, y justo debajo del nombre encontraremos varias pestañas, una de las cuales tiene un ícono de un libro y dice Wiki. Al apretar esta pestaña se nos presentará la opción de crear una wiki. Esta se puede editar con facilidad y permite tener varias páginas.

### Ejercicio 7
La diferencia principal entre la memoria dinámica y la estática es que esta última no da la posibilidad de ser modificada durante la ejecución del programa, mientras que la dinámica si. Al utilizar memoria estática se deben saber los datos de antemano, el tipo y la cantidad de estos. Por otro lado, al usar memoria dinámica, no es necesario tener esta información.

La memoria estática es la que se almacena en el Stack, de forma secuencial (lo que hace que sea de fácil acceso), y en la que se debe conocer el tamaño de las variables al momento de compilar. La memoria dinámica se almacena en el Heap, de forma aleatoria (por lo que es de acceso más lento en comparación con la estática), y se va asignando a medida que se necesita, pudiendo (y debiendo) liberarla al dejar de usarla (lo cual es tarea del programador).

La memoria dinámica se debe usar cuando no conocemos el tamaño de los datos al momento de ejecución (como cuando este depende de lo que ingrese el usuario) y para crear estructuras de datos que necesitan ser modificadas durante la ejecución. Por otro lado, la memoria estática debe usarse para declarar constantes, variables globales, o estructuras de datos con tamaño fijo conocido en al momento de compilar.

