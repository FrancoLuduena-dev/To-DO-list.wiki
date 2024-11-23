# Para poder ver la lista de tareas
Las tareas que generamos se guardan en una lista de una instancia de la clase ToDoLista.
para poder acceder a la misma, podemos utilizar diferentes métodos


### Utilizaremos la misma instancia que ya fue creada de la lista en los otros ejemplos
```typescript
import ToDoLista from "./toDoList";
const lista = new ToDoLista();
```

### Acceder a la lista completa de tareas
```typescript
// El método "getListaTareas()" permite acceeder a la lista de la instancia de la clase
let listaTareas = lista.getListaTareas();

// Ahora podemos devolverlo por consola si asi lo quisieramos, para poder imprimir todas las tareas de la lista
console.log(listaTareas);

// o sin directamente desde el método
console.log(lista.getListaTareas());
```

### Acceder solo a la lista de tareas que esten marcadas como completadas
```typescript
//el método setListaTareasCompletadas() genera y devuelve un listado, basado en el listado general, pero solo con las tareas 
//que esten marcadas como completadas (tanto el completado = true, como el porcentaje de avance en 100)
let listaCompletadas = setListaTareasCompletadas();

// Ahora podemos devolverlo por consola si asi lo quisieramos, para poder imprimir todas las tareas de la lista
console.log(listaCompletadas);

// o sin directamente desde el método
console.log(lista.setListaTareasCompletadas());
```


### Acceder solo a la lista de tareas que esten marcadas como pendientes
```typescript
//el método setListaTareasPendientes() genera y devuelve un listado, basado en el listado general, pero solo con las tareas 
//que esten marcadas como pendientes (tanto el completado = false, como el porcentaje de avance diferente a 100)
let listaPendientes = setListaTareasPendientes();

// Ahora podemos devolverlo por consola si asi lo quisieramos, para poder imprimir todas las tareas de la lista
console.log(listaPendientes);

// o sin directamente desde el método
console.log(lista.setListaTareasPendientes());
```
