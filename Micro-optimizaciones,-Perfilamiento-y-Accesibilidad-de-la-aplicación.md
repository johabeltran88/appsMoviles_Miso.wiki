## Micro-Optimizaciones
Utilizamos un inspeccionador de código en el cual pudimos observar errores de performance y/o advertencias básicas tales como:
* Variables que no se usaban en el código
* Librerías desactualizadas
* Recomendaciones de cambios de librerías

Con respecto a lo anterior, se describirán los cambios más significativos en la aplicación:
| Nombre del ajuste | ¿Dónde se realizó? | ¿Por qué se realizó? |
| ----------------- | ------------------ | -------------------- |
| Caché en los listados | En los repositorios tanto del álbum como del artista | * Al realizar un cambio sobre la lista, es decir, al agregar un álbum o un artista el caché será eliminado |
||| * Si no hay información en caché y el celular no tiene conexión retornará una lista vacía |
||| * Si no hay información en caché y el celular tiene conexión, se le solicitará el listado al servicio |
||| * Si hay información en caché, se retornará la misma |
||| Esto se realizó para disminuir el tiempo de consulta en los listados, evitando ir al servicio cada vez que acceden a los listados y no hay cambios presentes |
| Corrutinas | En el adaptador de servicio (NetworkAdapterService) para todas las Historias de usuario | Este ajuste se realizó para todos los métodos/Historias de usuario que tenemos implementados, los cuales son crear álbum, crear artista, crear coleccionista, crear comentario, traer álbumes y traer artistas. Esto con el objetivo de no bloquear el hilo principal con alguna de las acciones mencionadas anteriormente y en caso de que el hilo principal se encuentre ocupado, estas acciones se ejecutarán en segundo plano |
| Mejora Desempeño | Adaptadores de álbum y artista | Este ajuste se realizó para el listado tanto de álbumes como de artistas en el cual se verifica que si el listado que envía el repositorio es diferente al listado que se tiene en la vista, actualiza la lista de la vista, de lo contrario no hace nada; esto con el objetivo de evitar retransmitir las listas.

## Perfilamiento

En esta actividad, ejecutamos el perfilamiento antes y después de implementar las micro-optimizaciones, a continuación se podrá observar la diferencia:

### Energía Antes de agregar Micro-Optimizaciones
#### Al iniciar la aplicación
![image](https://github.com/johabeltran88/appsMoviles_Miso/assets/124108568/73906e5e-fdb7-4f50-8f15-f1972b3819e5)

### Energía Después de agregar Micro-Optimizaciones
#### Al iniciar la aplicación
![image](https://github.com/johabeltran88/appsMoviles_Miso/assets/124108568/4fa053a8-802f-4cd0-98fe-5d0e8f64cd10)

Se puede observar que con las micro-optimizaciones al iniciar la aplicación consume más energía que cuando no las tenía

### Energía Antes de agregar Micro-Optimizaciones
#### Durante el funcionamiento de la aplicación
![image](https://github.com/johabeltran88/appsMoviles_Miso/assets/124108568/58a32b8d-3b5a-4acd-ae04-7af3f1bca9ed)

### Energía Después de agregar Micro-Optimizaciones
#### Durante el funcionamiento de la aplicación
![image](https://github.com/johabeltran88/appsMoviles_Miso/assets/124108568/74e31ee6-1fc0-4179-84d0-b1c91c6279dc)

Por otro lado, de acuerdo a lo anterior, se observa que el consumo de energía durante la ejecución de las funciones de la aplicación se mantiene por debajo de light pero en general son muy parecidas las gráficas.

### Memoria Antes de agregar Micro-Optimizaciones
![image](https://github.com/johabeltran88/appsMoviles_Miso/assets/124108568/1dbf6692-30aa-4a8b-886b-6d22711d7c9a)

### Memoria Después de agregar Micro-Optimizaciones
![image](https://github.com/johabeltran88/appsMoviles_Miso/assets/124108568/c012252d-96f6-46dc-b17b-8eef1b03bce5)

En las imágenes anteriores se puede observar que con la optimización se activan los garbage collection memory; adicionalmente al inicio de la aplicación se observa una rampa de memoria mientras que en el antes la aplicación inicia utilizando la memoria en el valor de trabajo de operación; pero en general las gráficas tienen el mismo comportamiento durante cada actividad ejecutada.

### CPU Antes de agregar Micro-Optimizaciones
![image](https://github.com/johabeltran88/appsMoviles_Miso/assets/124108568/b8394f01-f5a9-4b67-80fa-1727b66bd5ca)

### CPU Después de agregar Micro-Optimizaciones
![image](https://github.com/johabeltran88/appsMoviles_Miso/assets/124108568/a9001b84-a6da-4258-a8c2-982cf611c68f)

Se puede observar que con las micro-optimizaciones al iniciar la aplicación consume más CPU que cuando no las tenía; después de que la aplicación ya ha iniciado el comportamiento del consumo de CPU busca ponerse constante a diferencia de la aplicación sin optimizaciones en la cual tiene unos picos y bajas del procesamiento de la CPU más pronunciados. Adicionalmente, se puede observar una reducción de los hilos de ejecución.

### Accesibilidad

Se hicieron pruebas de accesibilidad usando 3 estrategias distintas: 

1. Se uso la app de Accessibility scanner: 
A través del uso de esta app se lograron identificar varios errores o problemas de accesibilidad relacionados con el contraste y el tamaño de objetos en la UI.  
Estos errores fueron corregidos y los cambios fueron corroborados utilizando el scanner nuevamente. 

2. Se usó también el analizador de código estático de Android studio, el cual no arrojó ninguna observación, error, o advertencia que tuviera que ver con problemas de accesibilidad de la aplicación.  

3. Finalmente se utilizó la herramienta de Talk Back de Android, y se analizaron todos los elementos visuales de la app para asegurarnos de que la herramienta fuera precisa a la hora de describir dichos elementos. Corroboramos el correcto funcionamiento de la app al hacer pruebas manuales de todas las HUs implementadas hasta este Sprint, y cerciorándonos de que un usuario con discapacidad visual es capaz de tener un control absoluto de la app con la herramienta de TalkBack.  