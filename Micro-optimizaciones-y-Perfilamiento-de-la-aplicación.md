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

# CPU