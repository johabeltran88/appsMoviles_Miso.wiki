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

## Perfilamiento