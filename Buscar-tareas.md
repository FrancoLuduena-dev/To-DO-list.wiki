Cuando necesitamos buscar una o más tareas que ya fueron creadas, podemos hacerlo de distintas formas, dependiendo que información tengamos respecto a la tarea que necesitamos buscar.

### Utilizaremos la misma instancia que ya fue creada de la lista en los otros ejemplos
```typescript
import ToDoLista from "./toDoList";
const lista = new ToDoLista();
```

## buscar una tarea por su titulo
el método buscar(lista, titulo) de la clase BusquedaPorTitulo permite buscar una tarea por titulo, requiere 2 parametros para realizar la busqueda:
lista: la lista general de las tareas
titulo: el titulo (en formato string) de las tareas que queremos buscar
``` typescript
// importamos la clase de la busqueda a utilizar
import BusquedaPorTitulo from "./busqueda/busquedaPorTitulo";

//instanciamos la clase para poder utilizarla
const busquedaPorTitulo = new BusquedaPorTitulo();

// en este ejemplo, se buscaran tareas con el titulo "Reunión con el equipo de marketing"
let tareasBuscadas = busquedaPorTitulo.buscar(lista.getListaTareas(), "Reunión con el equipo de marketing");

// luego esto se puede utilizar para imprimirlo por consola
console.log(tareaBuscadas)

// o para poder modificarlos si asi se quisiera, accediendo por indice, ya que al devolver todas las tareas con el mismo titulo, 
//puede haber más de una

```

## buscar una tarea por una de sus etiquetas
el método buscar(lista, etiqueta) de la clase BusquedaPorEtiquetas permite buscar una tarea por alguna de sus etiquetas, requiere 2 parametros para realizar la busqueda:
lista: la lista general de las tareas
etiqueta: la etiqueta a utilizar (formato string) para ver que clases la poseen
``` typescript
// importamos la clase de la busqueda a utilizar
import BusquedaPorEtiqueta from "./busqueda/busquedaPorEtiqueta";

//instanciamos la clase para poder utilizarla
const busquedaPorEtiquetas = new BusquedaPorEtiqueta();

// en este ejemplo, se buscaran tareas con la etiqueta "etiquetaA"
let tareaBuscadas = busquedaPorEtiquetas.buscar(lista.getListaTareas(), "etiquetaA");

// luego esto se puede utilizar para imprimirlo por consola
console.log(tareaBuscadas)

// o para poder modificarlos si asi se quisiera, accediendo por indice, ya que al devolver todas las tareas que contengan dicha etiqueta,
// puede haber más de una

```

## buscar una tarea por su fecha de vencimiento
el método buscar(lista, fecha) de la clase BusquedaPorVencimiento permite buscar una tarea por su fecha de vencimiento, requiere 2 parametros para realizar la busqueda:
lista: la lista general de las tareas
fecha: la fecha (un objeto de tipo Date()) de las tareas a buscar

``` typescript
// importamos la clase de la busqueda a utilizar
import BusquedaPorVencimiento from "./busqueda/busquedaPorVencimiento";

//instanciamos la clase para poder utilizarla
const busquedaPorVencimiento = new BusquedaPorVencimiento();

// en este ejemplo, se buscaran tareas con fecha de vencimiento 25/10/2024, se utiliza un formato de busqueda YYYY-MM-DD
let tareaBuscadas = busquedaPorVencimiento.buscar(lista.getListaTareas(), new Date("2024/10/25"));

// luego esto se puede utilizar para imprimirlo por consola
console.log(tareaBuscadas)

// o para poder modificarlos si asi se quisiera, accediendo por indice, ya que al devolver todas las tareas que contengan dicha etiqueta,
// puede haber más de una

```
