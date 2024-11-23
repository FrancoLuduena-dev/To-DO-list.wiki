Una vez ingresadas varias tareas, vemos que necesitamos ordenar esas tareas de formas más convenientes para nuestro acceso.
Podemos realizar diferentes formas de ordenamiento en nuestras listas:
- Ordenar por el titulo de las tareas
- Ordenar por una de las etiquetas de la tarea
- Ordenar por fecha de vencimiento de las tareas
- Ordenar por nivel de prioridad de las tareas

### Utilizaremos la misma instancia que ya fue creada de la lista en los otros ejemplos
```typescript
import ToDoLista from "./toDoList";
const lista = new ToDoLista();
```

## Ordenar alfabeticamente la lista por el titulo de las tareas
el método ordenar(tareas, ascendente) de la clase OrdenarPorTitulo permite ordenar una tarea por su nivel de prioridad parametros para realizar la busqueda:
tareas : la lista de las tareas a ordenar (puede ser la lista de tareas general, una lista de tareas completadas, pendientes, o cualquier otra lista de tareas)
ascendente: este booleano nos permite marcar si deseamos que el ordenamiento sea de menor a mayor (poniendolo true) o de mayor a menor (poniendolo en false)
``` typescript
// importamos la clase de la busqueda a utilizar
import OrdenarPorTitulo from "./ordenarPorTitulo";

//instanciamos la clase para poder utilizarla
const ordenarPorTitulo = new OrdenarPorTitulo();

// Ordenar tareas por título en orden A-Z, en este ejemplo se creara una copia de la lista de tareas generales y se ordenará
    const tareasOrdenadasPorTituloAZ = ordenarPorTitulo.ordenar(lista.getListaTareas(), true);

// Ordenar tareas por titulo en orden Z-A, en este ejemplo se creara una copia de la lista de tareas generales y se ordenará
    const tareasOrdenadasPorTituloZA = ordenarPorTitulo.ordenar(lista.getListaTareas(), false);

// luego si quisieramos que la lista de tareas general termine con uno de estos ordenes, podemos enviarlo a la lista general
    lista.setListaTareas(tareasOrdenadasPorTituloAZ)

// o simplemente podemos imprimir por consola la lista de tareas ordenada
    console.log(tareasOrdenadasPorTituloZA)
```


## Ordenar alfabeticamente la lista por una etiqueta de las tareas
el método ordenar(tareas, ascendente) de la clase OrdenarPorEtiquetas permite ordenar una tarea por su nivel de prioridad, requiere 2 parametros para realizar la busqueda:
tareas : la lista de las tareas a ordenar (puede ser la lista de tareas general, una lista de tareas completadas, pendientes, o cualquier otra lista de tareas)
ascendente: este booleano nos permite marcar si deseamos que el ordenamiento sea de menor a mayor (poniendolo true) o de mayor a menor (poniendolo en false)
``` typescript
// importamos la clase de la busqueda a utilizar
import OrdenarPorEtiquetas from "./ordenarPorEtiquetas";

//instanciamos la clase para poder utilizarla
const ordenarPorEtiquetas = new OrdenarPorEtiquetas();

// Ordenar tareas por una etiqueta en orden A-Z, en este ejemplo se creara una copia de la lista de tareas completadas y se ordenará
    const tareasOrdenadasPorEtiquetaAZ = ordenarPorEtiquetas.ordenar(lista.setListaTareasCompletadas(), true);

// Ordenar tareas por una etiqueta en orden Z-A, en este ejemplo se creara una copia de la lista de tareas completadas y se ordenará
    const  tareasOrdenadasPorEtiquetaZA = ordenarPorEtiquetas.ordenar(lista.setListaTareasCompletadas(), false);

// Luego podemos imprimirlas por consola si asi lo deseamos
    console.log(tareasOrdenadasPorEtiquetaZA)


```

## Ordenar la lista por nivel de prioridad de las tareas
el método ordenar(tareas, ascendente) de la clase OrdenarPorPrioridad permite ordenar una tarea por su nivel de prioridad, requiere 2 parametros para realizar la busqueda:
tareas : la lista de las tareas a ordenar (puede ser la lista de tareas general, una lista de tareas completadas, pendientes, o cualquier otra lista de tareas)
ascendente: este booleano nos permite marcar si deseamos que el ordenamiento sea de menor a mayor (poniendolo true) o de mayor a menor (poniendolo en false)
``` typescript
// importamos la clase de la busqueda a utilizar
import OrdenarPorPrioridad from "./OrdenarPorPrioridad";

//instanciamos la clase para poder utilizarla
const ordenarPorPrioridad = new OrdenarPorPrioridad();

// Ordenar tareas por su nivel de prioridad en order ascendente, en este ejemplo se creara una copia de la lista de tareas pendientes y se ordenará
    const OrdenarPorPrioridadAsc = ordenarPorPrioridad.ordenar(lista.setListaTareasPendientes(), true);

// Ordenar tareas por su nivel de prioridad en order descendente, en este ejemplo se creara una copia de la lista de tareas pendientes y se ordenará
    const  OrdenarPorPrioridadDes = ordenarPorPrioridad.ordenar(lista.setListaTareasPendientes(), false);
    
// Luego podemos imprimirlas por consola si asi lo deseamos
console.log(OrdenarPorPrioridadDes)
```

## Ordenar la lista por fecha de vencimiento de las tareas
el método ordenar(tareas, ascendente) de la clase OrdenarPorFecha permite ordenar una tarea por su fecha de vencimiento, requiere 2 parametros para realizar la busqueda:
tareas : la lista de las tareas a ordenar (puede ser la lista de tareas general, una lista de tareas completadas, pendientes, o cualquier otra lista de tareas)
ascendente: este booleano nos permite marcar si deseamos que el ordenamiento sea de menor a mayor (poniendolo true) o de mayor a menor (poniendolo en false)
``` typescript
// importamos la clase de la busqueda a utilizar
import OrdenarPorFecha from "./OrdenarPorFecha";

//instanciamos la clase para poder utilizarla
const ordenarPorFecha = new OrdenarPorFecha();

// Ordenar tareas por su fecha de vencimiento en order ascendente, en este ejemplo se creara una copia de la lista de tareas pendientes y se ordenará
    const OrdenarPorFechaAsc = ordenarPorFecha.ordenar(lista.setListaTareasPendientes(), true);

// Ordenar tareas por su fecha de vencimiento en order descendente, en este ejemplo se creara una copia de la lista de tareas pendientes y se ordenará
    const  OrdenarPorFechaDes = ordenarPorFecha.ordenar(lista.setListaTareasPendientes(), false);

// Luego podemos imprimirlas por consola si asi lo deseamos
console.log(OrdenarPorFechaDes)
```


