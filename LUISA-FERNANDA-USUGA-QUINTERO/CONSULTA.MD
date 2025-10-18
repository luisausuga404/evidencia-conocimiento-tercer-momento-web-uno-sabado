# 📄 Taller de Asincronismo en JavaScript - Luisa Fernanda Usuga 
Pregunta 1: El Call Stack
1.1. ¿Qué es el Call Stack en JavaScript? Explícalo con una analogía del mundo real que facilite su comprensión.
1.2. ¿Qué significa el famoso error Maximum call stack size exceeded y cómo podrías provocarlo intencionalmente con un pequeño y simple fragmento de código? (Incluye el código de ejemplo).

## 1. Call Stack 

**Call Stack:**
1.1. ¿Qué es el Call Stack en JavaScript?
Call Stack (Pila de Llamadas) es una estructura de datos que registra las llamadas a funciones en ejecución. Funciona como una pila (LIFO - Last In, First Out) donde cada vez que se llama a una función, se añade a la pila, y cuando termina su ejecución, se elimina de la pila.
**Analogía del mundo real:** Imagina una pila de platos en un restaurante:
Cuando un cocinero prepara un plato (llama una función), lo coloca en la parte superior de la pila
Para servir el último plato preparado, debe tomar el de arriba primero

1.2. Error **"Maximum call stack size exceeded"**
Este error ocurre cuando el call stack excede su tamaño máximo, generalmente por recursión infinita o recursión muy profunda.
**ejemplo:** function contarHastaInfinito(numero) {
    console.log(numero);
    contarHastaInfinito(numero + 1); // Nunca termina
}

contarHastaInfinito(1);


