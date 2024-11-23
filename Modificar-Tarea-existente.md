# Modificar una tarea existente
Una vez que una tarea fue creada, para poder modificarla, sea por que tuvo avances o errores, utilizamos la clase ModificarTarea

``` typescript

// importamos las clases a utilizar

import ModificadorTarea from "./modificadorTarea";


// instanciamos los objetos necesarios para la modificación. Este ejemplo utiliza la lista de tareas ya creada en el ejemplo de creación de tareas 

const modificador = new ModificadorTarea(tareaModificable);

// relizamos las modificaciones a los parametros necesarios de modificar (solo utilizar los métodos de los parametros a modificar). En este ejemplo se modificaran todos los parametros.

let tareaModificable = lista.getTarea("Tarea 1")!;
    modificador.setTarea(tareaModificable);
    modificador.setTitulo("Nuevo titulo Tarea1")
        .setDescripcion("Nueva descripción de la Tarea 1")
        .setFechaVencimiento(new Date("2024/10/25"))
        .setCompletado(true)
        .setCategoria(categoria.Personal)
        .setPrioridad(prioridad.alta)
        .setPorcentajeAvance(100)
        .setEtiquetas(["nueva etiqueta1"])
        .agregarEtiqueta("nueva etiqueta2")
        .borrarEtiqueta("urgente");
```
