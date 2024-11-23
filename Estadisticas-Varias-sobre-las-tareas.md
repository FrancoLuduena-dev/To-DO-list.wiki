# Uso de la Clase CalculadoraEstadistica

La clase `CalculadoraEstadistica` se encarga de calcular estadísticas relacionadas con las tareas. Proporciona métodos para calcular la tasa de tareas completadas y el tiempo dedicado a cada tarea.

### Utilizaremos la misma instancia que ya fue creada de la lista en los otros ejemplos
```typescript
import ToDoLista from "./toDoList";
const lista = new ToDoLista();
```
### instancia de la clase CaculadoraEstadistica

``` typescript
import CalculadoraEstadistica from "./calculadoraEstadistica";
const calculadora = new CalculadoraEstadistica();
```

### Calcular la tasa de tareas completadas
Este método calcula la tasa de tareas completadas en porcentaje.
``` typescript
const tasaCompletadas = calculadora.calcularTasa(lista);

// luego se puede devolver por consola
console.log(`Tasa de tareas completadas: ${tasaCompletadas}%`);
```

### Calcular el tiempo dedicado a cada tarea
Este método calcula el tiempo dedicado a cada tarea en días.

- Si la tarea está completada, se calcula la diferencia entre la fecha de creación y finalización.
- Si la tarea no está completada, se calcula la diferencia entre la fecha de creación y la fecha actual.

```typescript
const tiempoDedicado = calculadora.calcularTiempoDedicado(lista);

//luego podemos imprimir dia por dia el tiempo que se tardó por tarea, hasta finalizarla si está finalizada
//o hasta la fecha de hoy si está pendiente
tiempoDedicado.forEach((dias, tarea) => {
    console.log(`Tarea: ${tarea.getTitulo()}, Tiempo dedicado: ${dias} días`);
});
```
