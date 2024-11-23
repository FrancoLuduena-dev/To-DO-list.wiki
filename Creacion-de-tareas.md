# Creación de una Tarea en la aplicación.
Este proceso utiliza la clase director y la clase ConstructorTarea para crear un objeto Tarea. Los objetos Tarea se guardan en una array de tareas en un objeto de la clase ToDoLista

``` typescript
// Primero importamos las clases a utilizar

import Director from "./director";
import ConstructorTarea from "./constructorTarea";
import ToDoLista from "./toDoList";

//Despues instanciamos los objetos para poder utilizarlos

const constructor = new ConstructorTarea();
const director = new Director(constructor);
const lista = new ToDoLista();

// Despues creamos una instancia de la Tarea por cada tarea de la lista
// Solo agregamos los atributos que necesitamos utilizar, el resto se pueden obviar.

let tareaACrear = director.construirTarea(() => {
    constructor.setTitulo("Tarea 1")
        .setDescripcion("Descripción de la Tarea 1")
        .setFechaVencimiento(new Date("2021/11/22"))
        .setPrioridad(prioridad.alta)
        .setCompletado(false)
        .setPorcentajeAvance(25)
        .setCategoria(categoria.Trabajo)
        .setEtiquetas(["importante", "urgente"]);
});

//Por ultimo, una vez definido los parametros de la tarea, la creamos y la guardamos en la lista que va a contenerla.

lista.agregarALista(tareaACrear);

``` 