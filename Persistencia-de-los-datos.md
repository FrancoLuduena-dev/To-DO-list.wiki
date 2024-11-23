Para no perder todos nuestros datos cada vez que cerramos el programa, nuestro programa permite guardar los datos en un archivo tipo JSON y cargarlos al iniciar el programa.
Este proceso utiliza la clase persistencia que se encarga de guardar y cargar los datos en un archivo JSON.
Este proceso se encuentra ya automatiza en el index, en el método main, pero se explicara sus pasos.

### Utilizaremos la misma instancia que ya fue creada de la lista en los otros ejemplos
```typescript
import Director from "./director";
import ConstructorTarea from "./constructorTarea";
import ToDoLista from "./toDoList";
const constructor = new ConstructorTarea();
const director = new Director(constructor);
const lista = new ToDoLista();
```

### Instancia de la clase Persistencia
import Persistencia from "./persistencia/persistencia";
const persistencia = new Persistencia(constructor, lista, director);

### Obtener la base de datos ya guardada
Al iniciar el programa, se cargan las tareas que ya habían sido creadas anteriormente y se ponen en la lista de tareas
```typescript
async obtenerBaseDeDatos(){
  const datos = await file.leerArchivo('tareas.json');
  datos.forEach((dato: any) => {
    const tarea = this.director.construirTarea(() => {
      this.constructorTarea
        .setTitulo(dato.titulo)
        .setDescripcion(dato.descripcion)
        .setFechaVencimiento(new Date(dato.fechaVencimiento))
        .setPrioridad(dato.prioridad)
        .setCompletado(dato.completado)
        .setPorcentajeAvance(dato.porcentajeAvance)
        .setCategoria(dato.categoria)
        .setEtiquetas(dato.etiquetas);
    });
    this.lista.agregarALista(tarea);
  });
}
```
Este proceso recorre el archivo JSON con los datos guardados anteriormente, y los instancia en la lista del programa 

### Guardar base de datos
Al finalizar el programa, se guardan todas las tareas de la lista general en un archivo JSON
``` typescript
async guardarBaseDeDatos() {
  const tareas = this.lista.getListaTareas().map(tarea => ({
    titulo: tarea.getTitulo(),
    descripcion: tarea.getDescripcion(),
    fechaVencimiento: tarea.getFechaVencimiento(),
    prioridad: tarea.getPrioridad(),
    completado: tarea.getCompletado(),
    porcentajeAvance: tarea.getPorcentajeAvance(),
    categoria: tarea.getCategoria(),
    etiquetas: tarea.getEtiquetas()
  }));
  await file.escribirArchivo('tareas.json', tareas);
}
```